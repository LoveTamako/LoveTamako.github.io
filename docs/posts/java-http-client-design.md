---
title: Java HTTP 调用设计：从基本模型到统一调用层
date: 2026-11-03
type: post
tags: [Java, HTTP, 分布式系统, 系统架构]
description: 介绍 Java 应用调用 HTTP 接口的基本模型，分析 HTTP 调用的结果分类方式，并基于 JDK HttpClient 实现一层轻量的统一调用封装，把底层返回的响应和抛出的异常转换为 COMPLETED、FAILED、UNKNOWN 三种调用结果。
---

# Java HTTP 调用设计：从基本模型到统一调用层

## 1. HTTP 调用的基本模型

### 1.1 HTTP 是什么

HTTP（Hypertext Transfer Protocol，超文本传输协议）是一种应用层通信协议，采用请求—响应（Request-Response）模型，定义了客户端与服务端之间如何交换数据。

在实际开发中，无论是前端调用后端、微服务之间相互调用，还是调用第三方系统提供的接口，本质上都是通过 HTTP 请求和响应来完成通信。

本文不打算详细介绍 HTTP 的底层原理，而是重点讨论一次调用结束后该如何判断结果，并结合 Java 代码实现一层轻量的统一封装，把底层客户端返回的响应和抛出的异常转换为统一的调用结果。

::: info 其他通信方式

HTTP 并不是唯一的网络通信方式。实际开发中，我们还经常会接触到 WebSocket、gRPC 等技术，它们的通信方式和适用场景有所不同：

- **HTTP**：通常采用请求—响应（Request-Response）模型，适用于常见的接口调用和资源访问。
- **WebSocket**：建立连接后，客户端和服务端可以进行双向实时通信，常用于实时消息推送、在线聊天等场景。
- **gRPC**：基于 HTTP/2 实现远程过程调用（RPC），常用于微服务之间的通信。

:::

### 1.2 一次 HTTP 调用的执行过程

从调用方的角度来看，一次 HTTP 调用其实很简单，本质上就是发送一个请求（Request），然后接收一个响应（Response）。

下面以客户端调用服务端接口为例：

```text
          客户端                             服务端
            |                                 |
            | -------- HTTP Request --------> |
            |                                 |
            | <------- HTTP Response -------- |
            |                                 |
```

1. **请求**：客户端根据接口定义构造 HTTP 请求，并将请求发送给服务端。
2. **处理**：服务端接收到请求后进行处理，并将处理结果封装成 HTTP 响应返回给客户端。
3. **响应**：客户端收到响应后，解析 HTTP 状态码和响应内容，获取本次请求的处理结果。

以上就是一次 HTTP 调用最基本的过程。实际开发中，这个过程并不总是能够顺利完成，下面我们就来看看 HTTP 调用过程中可能遇到的问题。

### 1.3 HTTP 调用面临的核心问题

从前面的调用过程可以看出，一次 HTTP 调用主要涉及客户端发送请求和接收响应两个阶段。理想情况下，请求能够正常发送，服务端能够成功处理，并将处理结果正常返回给客户端。但在实际开发中，网络通信可能出现各种异常，导致调用过程无法按照预期完成。

从客户端的角度来看，HTTP 调用主要面临两类问题：

1. **请求发送失败：**客户端可能因为网络异常、DNS 解析失败、连接被拒绝等原因，无法成功建立连接或完成请求发送。这种情况下，客户端可能无法将请求正常发送到服务端；如果请求发送过程中发生异常，也可能无法确定服务端是否已经收到完整请求。

2. **响应接收失败或超时：**客户端完成请求发送后，需要等待服务端处理并返回响应。但由于服务端处理时间过长、网络中断或响应数据丢失等原因，客户端可能无法正常收到响应，最终触发读取超时或连接异常。

需要特别注意的是，客户端没有收到响应，并不代表服务端没有处理请求。服务端可能已经成功完成业务操作，只是响应没有正常返回客户端。这种情况下，客户端无法确定本次调用究竟成功还是失败。

这两类问题看起来比较简单，但它们共同指向一个绕不开的问题：一次调用究竟是成功了、失败了，还是无法确定？这正是下一章要讨论的调用结果分类。

## 2. HTTP 调用结果分类

从上面的分析可以看出，HTTP 调用的结果并非只有成功和失败：在通信过程中发生异常或超时时，客户端可能无法确定请求是否已经到达服务端，也无法判断服务端是否已经执行了对应的业务操作。因此，需要引入更细粒度的结果分类。

从调用方的角度来看，一次 HTTP 调用可以分为以下三种结果：

| 调用结果 | 含义 | 判断依据 | 典型场景 |
|---|---|---|---|
| COMPLETED | 调用已完成 | 完整接收到 HTTP 响应，包括状态行、响应头和响应体，不论 HTTP 状态码是多少 | HTTP 200 正常响应、HTTP 500 错误响应 |
| FAILED | 请求发送失败 | 能够确认请求数据尚未发送到服务端 | DNS 解析失败、连接建立超时或被拒绝、连接池获取连接超时、TLS 握手失败 |
| UNKNOWN | 调用结果未知 | 无法确认请求是否已经到达服务端，或未能收到完整响应 | 请求发送过程中连接中断、读取响应超时、响应体读取中断 |

**FAILED 与 UNKNOWN 的分界，在于能否确认请求数据尚未发送到服务端**。能够确认请求尚未发送，则判定为 FAILED；请求已经发送或无法确认时，一律按 UNKNOWN 处理。例如，发送请求过程中连接中断，可能已有部分数据到达服务端，也可能尚未发送任何数据。在无法确认的情况下，就不能将其判定为 FAILED。

需要明确的是，上述调用结果仅描述 **HTTP 调用层的通信结果**，而不是业务操作的执行结果。两者的职责边界如下：

- **调用层**：负责发送 HTTP 请求、接收 HTTP 响应，并判断本次通信过程是否完成。
- **业务层**：结合 HTTP 状态码、响应内容和接口约定，进一步判断业务操作是否成功。

因此，三种调用结果能推导出的业务结论并不相同：

- **COMPLETED 不等于业务成功**：只表示客户端已经收到完整的 HTTP 响应，响应中仍可能包含业务错误。业务层可以根据 HTTP 状态码、响应内容和接口约定进一步判断实际结果。
- **FAILED 意味着本次请求不会触发远端业务操作**：因此可以在排除故障后重新发起调用。
- **UNKNOWN 不等于业务失败**：客户端无法确认远端是否已经执行操作，服务端可能已经完成业务处理，只是响应没有完整返回。在没有幂等性保障或状态确认机制的情况下，直接重试可能导致业务操作重复执行。因此，应结合接口幂等性、业务状态查询等机制进一步确认实际执行结果，再决定是否重试。

本章后续将以这三种调用结果为基础，介绍如何在现有 HTTP Client 之上实现一层统一的调用封装。

::: tip 为什么现有框架没有统一的调用结果分类？

既然 `COMPLETED`、`FAILED`、`UNKNOWN` 能够更清晰地描述一次 HTTP 调用的结果，为什么 Apache HttpClient、OkHttp、Spring RestClient 等成熟框架没有直接提供这样的分类？

主要有两个原因。

**1. 技术上难以完全统一**

HTTP 协议只规定了请求和响应的交互方式，并没有定义客户端应该把一次调用抽象成什么结果。`COMPLETED` 相对容易判断，即客户端收到了完整的 HTTP 响应；难点在于 `FAILED` 与 `UNKNOWN` 的分界，它取决于请求报文究竟写出了多少。而这个信息在异常发生时往往已经丢失：客户端知道自己抛出了什么异常，却不知道自己有没有把请求写完。

例如，连接建立失败时可以确认请求尚未发送；而请求发送过程中连接中断，就无法确定服务端是否已经收到完整请求。同一个 `SocketTimeoutException` 可能来自连接阶段，也可能来自读取阶段，仅凭异常类型同样无法区分。由于不同客户端的底层实现和异常模型并不一致，很难通过统一的异常类型准确判断调用结果。

**2. 不同系统的处理需求不同**

即使能够统一识别调用结果，不同系统对结果的处理策略也不一样。例如，`UNKNOWN` 是否允许重试、是否需要查询业务状态，以及如何保证幂等性，都取决于具体业务场景。

现有框架通常提供底层通信能力、异常处理机制，以及重试、熔断等通用扩展能力，而将具体的调用结果模型和处理策略留给上层应用决定。

因此，这层分类只能由应用自己补上：我们不需要重新实现 HTTP 客户端，而是可以在现有客户端之上增加一层轻量级封装，统一调用结果分类和处理规范。

:::

## 3. 统一 HTTP 调用层的设计与实现

前面已经将 HTTP 调用结果划分为 `COMPLETED`、`FAILED` 和 `UNKNOWN` 三种状态。接下来，我们将基于现有 Java HTTP Client，在其之上增加一层轻量级封装，统一处理 HTTP 请求、响应以及调用结果的识别与转换。

本章以 JDK `HttpClient` 为例，给出这层封装的具体实现。

::: tip 代码所用的 JDK 版本

文中代码基于 JDK 17 编写，涉及的新语法与最低版本要求如下：

- `java.net.http.HttpClient`：Java 11 及以上
- `CallResult` 使用的 `record`：Java 16 及以上

如果项目版本低于 Java 16，可以将 `record` 改写为普通类，并自行实现构造器、访问器以及 `equals()`、`hashCode()`、`toString()` 等方法。

:::

### 3.1 整体设计与代码结构

在正式编写代码之前，先通过下面的目录结构了解统一 HTTP 调用层的整体设计。

```text
http/
├── CallStatus.java       // 状态枚举
├── CallResult.java       // 结果对象
└── HttpCallExecutor.java // 请求执行器
```

其中，`HttpCallExecutor` 基于底层 `HttpClient` 执行请求，并根据执行过程判断调用结果；`CallStatus` 和 `CallResult` 负责定义和封装调用结果。

接下来，我们按照实现顺序，先定义调用结果模型，再实现请求执行器。

### 3.2 调用结果模型

#### CallStatus

`CallStatus` 是一个枚举，对应第二章介绍的三种调用结果：

```java
public enum CallStatus {

    /**
     * 已收到完整 HTTP 响应
     */
    COMPLETED,

    /**
     * 能够确认请求数据尚未发送到服务端
     */
    FAILED,

    /**
     * 无法确认请求是否已发送，或响应是否完整
     */
    UNKNOWN
}
```

#### CallResult

`CallResult` 用于保存一次 HTTP 调用结束后的完整结果，包括调用状态、HTTP 响应和异常信息：

```java
/**
 * 一次 HTTP 调用的完整结果。
 *
 * @param status   调用结果状态
 * @param response 完整 HTTP 响应，仅 COMPLETED 时存在
 * @param cause    调用异常，FAILED 与 UNKNOWN 时存在
 */
public record CallResult<T>(
        CallStatus status,
        T response,
        Throwable cause
) {

    /**
     * 已收到完整 HTTP 响应。
     */
    public static <T> CallResult<T> completed(T response) {
        return new CallResult<>(CallStatus.COMPLETED, response, null);
    }

    /**
     * 能够确认请求数据尚未发送到服务端。
     */
    public static <T> CallResult<T> failed(Throwable cause) {
        return new CallResult<>(CallStatus.FAILED, null, cause);
    }

    /**
     * 无法确认远端是否已经执行，需结合幂等性或状态查询处理。
     */
    public static <T> CallResult<T> unknown(Throwable cause) {
        return new CallResult<>(CallStatus.UNKNOWN, null, cause);
    }
}
```

**实现要点**

- **`record`**：`CallResult` 是典型的数据载体，使用 `record` 可以自动生成构造器、访问器以及 `equals()`、`hashCode()`、`toString()` 等方法，减少样板代码。
- **静态工厂约定字段组合**：`completed()`、`failed()`、`unknown()` 分别创建三种状态的结果对象，并在方法内部固定字段搭配——`COMPLETED` 只带完整响应，`cause` 为 `null`；`FAILED` 和 `UNKNOWN` 的 `response` 为 `null`，异常放在 `cause` 中。调用方不必手动填写三个字段，也不会拼出与状态矛盾的组合。
- **泛型**：适配不同 HTTP 客户端的响应类型。例如，JDK `HttpClient` 使用 `HttpResponse<byte[]>`，Apache HttpClient 和 OkHttp 也可以使用各自的响应类型，无需修改 `CallResult`。
- **职责边界**：`CallResult` 只负责承载调用结果，不负责判定结果。具体由哪种状态表示，由 `HttpCallExecutor` 根据请求执行过程和异常信息判断。

需要注意，上述约定并没有被强制校验：调用方仍然可以直接通过构造器创建一个状态为 `COMPLETED`、但 `response` 为 `null` 的对象。现阶段先保持实现简单，后续如果需要严格保证结果对象的合法性，再考虑增加构造器校验。

### 3.3 HTTP 请求执行器（HttpCallExecutor）

有了调用结果模型之后，还需要一个组件负责执行 HTTP 请求，并将底层 HTTP Client 返回的响应或抛出的异常转换为统一的调用结果。这个组件就是位于统一调用层与底层 HTTP Client 之间的 `HttpCallExecutor`，主要承担以下职责：

- **请求执行**：准备 HTTP 请求，组装请求头和请求体，并调用底层 HTTP Client 发送请求、接收响应。
- **结果转换**：根据请求执行情况及其产生的响应或异常，判断调用状态，并封装为 `CallResult`。

通过这层封装，调用方只需要提供请求构建逻辑和执行参数，就可以获得统一的 `CallResult`，而不需要直接处理底层 HTTP Client 的响应和异常。

#### HttpCallExecutor 实现

```java
import java.io.IOException;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.Objects;
import java.util.function.Supplier;

public class HttpCallExecutor {

    private final HttpClient httpClient;

    public HttpCallExecutor(HttpClient httpClient) {
        this.httpClient = Objects.requireNonNull(httpClient);
    }

    /**
     * 准备并执行 HTTP 请求，返回统一的调用结果。
     */
    public CallResult<HttpResponse<byte[]>> execute(
            Supplier<HttpRequest> requestSupplier) {

        Objects.requireNonNull(requestSupplier);

        HttpRequest request;

        try {
            // 准备 HTTP 请求
            request = Objects.requireNonNull(requestSupplier.get());

        } catch (RuntimeException e) {

            // 请求尚未交给底层客户端执行
            return CallResult.failed(e);
        }

        try {
            // 发起请求，并完整读取响应体
            HttpResponse<byte[]> response = httpClient.send(
                    request,
                    HttpResponse.BodyHandlers.ofByteArray()
            );

            return CallResult.completed(response);

        } catch (InterruptedException e) {

            // 恢复线程中断状态
            Thread.currentThread().interrupt();

            return CallResult.unknown(e);

        } catch (IOException e) {

            return CallResult.unknown(e);
        }
    }
}
```

**实现要点**

- **根据执行阶段判断调用结果**：异常类型难以穷举，也不能始终准确反映请求执行到了哪个阶段，因此不按异常类型逐一映射，而是看请求执行所处的位置和已有信息。请求尚未交给底层客户端执行时，可以确定请求未发送，返回 `FAILED`；进入底层客户端执行阶段后，如果无法确认请求是否已经发送或响应是否完整接收，则保守返回 `UNKNOWN`。这种方式避免了复杂的异常分类逻辑，也降低了对具体 HTTP Client 实现细节的依赖。

- **底层客户端解耦**：`HttpClient` 由外部创建并注入，执行器不负责客户端配置，支持客户端复用。执行器将底层响应和异常统一转换为 `CallResult`，不依赖具体客户端的异常类型，便于后续替换底层实现。

- **使用 Supplier 延迟构建请求**：通过 `Supplier<HttpRequest>` 接收请求构建逻辑，执行器调用 `get()` 时才真正构建请求。例如：

  ```java
  CallResult<HttpResponse<byte[]>> result = executor.execute(() ->
          HttpRequest.newBuilder()
                  .uri(URI.create("https://example.com/api"))
                  .header("Content-Type", "application/json")
                  .POST(HttpRequest.BodyPublishers.ofString("{\"name\":\"test\"}"))
                  .build()
  );
  ```

  Lambda 表达式作为请求构建逻辑传入，执行器可以统一控制请求的构建和执行时机。


### 3.4 使用示例

完成统一 HTTP 调用层的封装后，调用方就可以通过 `HttpCallExecutor` 执行 HTTP 请求，而不必直接处理底层 `HttpClient` 的响应和异常。

首先，创建并配置底层 `HttpClient`，然后将其注入 `HttpCallExecutor`：

```java
HttpClient httpClient = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(5))
        .build();

HttpCallExecutor executor = new HttpCallExecutor(httpClient);
```

这里将连接超时时间设置为 5 秒，并将创建好的 `HttpClient` 注入执行器。实际项目中，可以根据业务需要配置请求超时、代理、重定向等参数，并复用同一个 `HttpClient` 实例。

接下来，以查询用户信息为例，通过 `execute()` 方法发起 HTTP 请求：

```java
CallResult<HttpResponse<byte[]>> result = executor.execute(() ->
        HttpRequest.newBuilder()
                .uri(URI.create("https://example.com/api/users/1001"))
                .timeout(Duration.ofSeconds(10))
                .GET()
                .build()
);
```

调用方通过 Lambda 表达式提供请求构建逻辑，执行器负责调用该逻辑获取 `HttpRequest`，再交给底层 `HttpClient` 执行，最终返回统一的 `CallResult`。

拿到调用结果后，根据 `CallStatus` 进行处理：

```java
switch (result.status()) {

    case COMPLETED -> {
        HttpResponse<byte[]> response = result.response();

        int statusCode = response.statusCode();
        String body = new String(
                response.body(),
                StandardCharsets.UTF_8
        );

        // 根据 HTTP 状态码、响应体及接口约定判断业务结果
        System.out.println("HTTP 状态码：" + statusCode);
        System.out.println("响应内容：" + body);
    }

    case FAILED -> {
        // 能够确认请求数据尚未发送到服务端
        Throwable cause = result.cause();
        System.err.println("HTTP 请求执行失败：" + cause.getMessage());
    }

    case UNKNOWN -> {
        // 无法确认远端是否已经执行
        Throwable cause = result.cause();
        System.err.println("HTTP 调用结果未知：" + cause.getMessage());

        // 根据业务情况，通过幂等机制或状态查询确认执行结果
    }
}
```

从上述代码可以看出，调用方只需要关注统一的三种调用状态，而不必了解底层 HTTP Client 抛出了什么异常。

其中，`COMPLETED` 表示已经完整收到 HTTP 响应，并不代表业务处理成功。例如，服务端可能返回 HTTP 200，但响应体中的业务状态码表示操作失败；也可能返回 HTTP 500，并携带具体的错误信息。因此，调用方还需要结合 HTTP 状态码、响应体以及接口约定判断最终的业务结果。

对于 `FAILED`，由于能够确认请求数据尚未发送到服务端，因此可以在问题排除后重新发起请求。对于 `UNKNOWN`，则不能直接认定远端操作失败，也不应盲目重试，而应结合业务幂等性、状态查询等机制进一步确认。

通过以上示例，可以看到统一 HTTP 调用层将底层 HTTP 请求执行与结果识别封装在一起，使调用方能够使用一致的方式处理不同的调用结果，同时保留业务层对 HTTP 响应的自主判断能力。
