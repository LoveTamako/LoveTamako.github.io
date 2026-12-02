---
title: Java HTTP 调用设计：从结果分类到统一调用层
date: 2026-11-03
type: post
tags: [Java, HTTP, 系统架构]
description: 介绍 Java 应用调用 HTTP 接口的基本模型，重点分析 HTTP 调用结果的分类方式，并基于 JDK HttpClient 实现轻量级的统一调用封装，根据请求执行阶段及相关信息，将调用结果归类为 COMPLETED、FAILED 和 UNKNOWN 三种状态。
---

# Java HTTP 调用设计：从结果分类到统一调用层

## 1. HTTP 调用的基本模型

### 1.1 HTTP 是什么

HTTP（Hypertext Transfer Protocol，超文本传输协议）是一种应用层通信协议，采用请求—响应（Request-Response）模型，定义了客户端与服务端之间如何交换数据。

在实际开发中，无论是前端调用后端、微服务之间相互调用，还是调用第三方系统提供的接口，本质上都是通过 HTTP 请求和响应来完成通信。

本文不打算详细介绍 HTTP 的底层原理，而是重点讨论一次调用结束后该如何判断结果，并结合 Java 代码实现一层轻量的统一封装，将底层客户端返回的响应和抛出的异常转换为统一的调用结果。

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
3. **响应**：客户端收到响应后，读取 HTTP 状态码和响应内容，交由上层业务逻辑进一步处理。

以上就是一次 HTTP 调用最基本的过程。实际开发中，这个过程并不总是能够顺利完成，下面我们来看看 HTTP 调用过程中可能遇到的问题。

### 1.3 HTTP 调用面临的核心问题

从前面的调用过程可以看出，一次 HTTP 调用主要涉及客户端发送请求和接收响应两个阶段。理想情况下，请求能够正常发送，服务端能够成功处理，并将处理结果正常返回给客户端。但在实际开发中，网络通信可能出现各种异常，导致调用过程无法按照预期完成。

从客户端的角度来看，HTTP 调用主要面临两类问题：

1. **请求发送失败**：客户端可能因为网络异常、DNS 解析失败、连接被拒绝等原因，无法成功建立连接或完成请求发送。这种情况下，客户端可能无法将请求正常发送到服务端；如果请求发送过程中发生异常，也可能无法确定服务端是否已经收到完整请求。

2. **响应接收失败或超时**：客户端完成请求发送后，需要等待服务端处理并返回响应。但由于服务端处理时间过长、网络中断或响应数据丢失等原因，客户端可能无法正常收到响应，最终触发读取超时或连接异常。

需要特别注意的是，客户端没有收到响应，并不代表服务端没有处理请求。服务端可能已经成功完成业务操作，只是响应没有正常返回客户端。这种情况下，客户端无法确定本次调用究竟成功还是失败。

这两类问题看起来比较简单，但它们共同指向一个绕不开的问题：一次调用究竟是成功了、失败了，还是无法确定？这正是下一章要讨论的调用结果分类。

## 2. HTTP 调用结果分类

从上面的分析可以看出，HTTP 调用的结果并非只有成功和失败：在通信过程中发生异常或超时时，客户端可能无法确定请求是否已经到达服务端，也无法判断服务端是否已经执行了对应的业务操作。因此，需要引入更细粒度的结果分类。

从调用方的角度来看，一次 HTTP 调用可以分为以下三种结果：

| 调用结果 | 含义 | 判断依据 | 典型场景 |
|---|---|---|---|
| COMPLETED | 调用已完成 | 完整接收到 HTTP 响应，包括状态行、响应头和响应体，不论 HTTP 状态码是多少 | HTTP 200 正常响应、HTTP 500 错误响应 |
| FAILED | 请求未发送 | 能够确认 HTTP 请求数据尚未发送到服务端 | DNS 解析失败、连接建立超时或被拒绝、连接池获取连接超时、TLS 握手失败 |
| UNKNOWN | 调用结果未知 | 无法确认请求是否已经发送，或未能收到完整响应 | 请求发送过程中连接中断、读取响应超时、响应体读取中断 |

**FAILED 与 UNKNOWN 的分界，在于能否确认 HTTP 请求数据尚未发送到服务端。** 能够确认请求尚未发送，则判定为 FAILED；请求已经发送或无法确认时，则按 UNKNOWN 处理。例如，发送请求过程中连接中断，可能已有部分数据到达服务端，也可能尚未发送任何数据。在无法确认的情况下，就不能将其判定为 FAILED。

需要说明的是，表格中的典型场景是从结果定义出发的判断示例，并不意味着所有 HTTP 客户端都能准确识别这些场景。例如，DNS 解析失败、连接建立失败和 TLS 握手失败，在能够确认 HTTP 请求数据尚未发送的前提下，可以归类为 FAILED。但具体客户端是否能够提供足够的执行阶段信息，还取决于其底层实现。

需要明确的是，上述调用结果仅描述 **HTTP 调用层的通信结果**，而不是业务操作的执行结果。两者的职责边界如下：

- **调用层**：负责发送 HTTP 请求、接收 HTTP 响应，并判断本次通信过程是否完成。
- **业务层**：结合 HTTP 状态码、响应内容和接口约定，进一步判断业务操作是否成功。

因此，三种调用结果能推导出的业务结论并不相同：

- **COMPLETED 不等于业务成功**：只表示客户端已经收到完整的 HTTP 响应，响应中仍可能包含业务错误。业务层可以根据 HTTP 状态码、响应内容和接口约定进一步判断实际结果。
- **FAILED 表示本次 HTTP 请求不会触发远端业务操作**：因为能够确认请求数据尚未发送到服务端，因此可以在排除故障后重新发起调用。
- **UNKNOWN 不等于业务失败**：客户端无法确认远端是否已经执行操作，服务端可能已经完成业务处理，只是响应没有完整返回。在没有幂等性保障或状态确认机制的情况下，直接重试可能导致业务操作重复执行。因此，应结合接口幂等性、业务状态查询等机制进一步确认实际执行结果，再决定是否重试。

明确了三种调用结果的定义及判断依据后，接下来将基于现有 HTTP Client 实现一层轻量级封装，将底层响应和异常统一转换为这三种调用结果。

::: tip 为什么现有框架没有统一的调用结果分类？

既然 `COMPLETED`、`FAILED`、`UNKNOWN` 能够更清晰地描述 HTTP 调用结果，为什么 Apache HttpClient、OkHttp、Spring RestClient 等成熟框架没有直接提供这样的分类？

主要有两个原因。

**1. 技术上难以统一判断**

HTTP 协议并没有规定客户端如何抽象调用结果。尤其是 `FAILED` 和 `UNKNOWN` 的区分，需要判断请求数据是否已经发送到服务端，而客户端发生异常时往往无法获取这一信息。例如，连接建立失败可以确认请求尚未发送，但请求发送过程中连接中断，就无法确定服务端是否已经收到请求。不同 HTTP Client 的底层实现和异常模型也不相同，因此很难通过统一的异常类型准确判断调用结果。

**2. 业务上的处理策略不同**

即使能够统一识别调用结果，不同业务对结果的处理方式也不一样。例如，`UNKNOWN` 是否需要重试、是否需要查询远端状态，以及如何保证幂等性，都取决于具体业务场景。

因此，现有框架主要提供底层 HTTP 通信能力，而具体的调用结果分类和处理策略可以由应用在现有客户端之上通过轻量级封装实现，无需重新实现 HTTP 客户端。

:::
## 3. 统一 HTTP 调用层的设计与实现

前面已经明确了 HTTP 调用结果的三种状态及其判断依据。本章以 JDK 17 提供的 `HttpClient` 为例，在现有 HTTP 客户端之上实现一层轻量级封装，将底层响应和异常转换为统一的调用结果。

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

    /**
     * 获取完整响应；如果调用结果不是 COMPLETED，则抛出异常。
     */
    public T requireCompleted() {
        return switch (status) {
            case COMPLETED -> response;
            case FAILED, UNKNOWN -> throw new CallResultException(status, cause);
        };
    }

    /**
     * 调用结果异常，保留原始调用状态。
     */
    public static class CallResultException extends RuntimeException {

        private final CallStatus status;

        public CallResultException(CallStatus status, Throwable cause) {
            super("HTTP 调用结果：" + status, cause);
            this.status = status;
        }

        public CallStatus status() {
            return status;
        }
    }
}
```

**实现要点**

- **`record`**：`CallResult` 是典型的数据载体，使用 `record` 可以自动生成构造器、访问器以及 `equals()`、`hashCode()`、`toString()` 等方法，减少样板代码。
- **静态工厂方法**：`completed()`、`failed()`、`unknown()` 分别创建三种状态的结果对象，并在方法内部约定字段组合——`COMPLETED` 保存完整响应，`cause` 为 `null`；`FAILED` 和 `UNKNOWN` 的 `response` 为 `null`，异常放在 `cause` 中。调用方不必手动填写三个字段，能够减少创建出状态与字段不匹配对象的情况。
- **泛型**：适配不同 HTTP 客户端的响应类型。例如，JDK `HttpClient` 使用 `HttpResponse<byte[]>`，Apache HttpClient 和 OkHttp 也可以使用各自的响应类型，无需修改 `CallResult`。
- **结果提取**：`requireCompleted()` 用于统一检查调用状态。如果状态为 `COMPLETED`，直接返回响应；如果状态为 `FAILED` 或 `UNKNOWN`，则抛出携带原始调用状态的 `CallResultException`，方便上层区分两种情况。

需要注意，上述约定并没有被强制校验：由于 `record` 的规范构造器仍然是公开的，调用方可以直接通过构造器创建一个状态为 `COMPLETED`、但 `response` 为 `null` 的对象。现阶段先保持实现简单，后续如果需要严格保证结果对象的合法性，再考虑增加构造器校验。

### 3.3 HTTP 请求执行器（HttpCallExecutor）

有了调用结果模型之后，还需要一个组件负责执行 HTTP 请求，并将请求执行过程中需要处理的响应和异常转换为统一的调用结果。这个组件就是位于统一调用层与底层 HTTP Client 之间的 `HttpCallExecutor`，主要承担以下职责：

- **请求执行**：接收请求构建逻辑，准备 HTTP 请求，并调用底层 HTTP Client 发送请求、接收响应。
- **结果转换**：根据请求执行情况，将完整响应、请求构建阶段的异常以及通信阶段的异常转换为对应的 `CallResult`。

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
- **根据执行阶段判断调用结果**：异常类型难以准确反映请求执行到了哪个阶段，因此不按异常类型逐一映射，而是根据请求执行所处的阶段及已有信息进行判断。

  - **FAILED**：请求尚未交给底层 HTTP Client 执行，可以确认请求数据尚未发送到服务端，因此返回 `FAILED`。
  - **UNKNOWN**：已经进入 `send()` 阶段，但无法确认请求是否已经发送，或者响应是否完整接收，因此保守返回 `UNKNOWN`。

  需要注意，第二章列举的典型场景是从结果定义出发的判断示例，并不意味着当前实现能够识别所有这些场景。JDK `HttpClient` 并未完整暴露底层请求执行阶段，因此当前实现将 `send()` 阶段发生的 `IOException` 和 `InterruptedException` 统一归类为 `UNKNOWN`，即使其中部分异常实际发生在请求发送之前，也不进一步区分。

- **客户端配置与结果封装分离**：`HttpClient` 由外部创建并注入，执行器不负责客户端配置，便于复用客户端实例。执行器根据请求执行情况将响应和异常转换为 `CallResult`，避免调用方重复编写结果转换逻辑。需要注意，当前执行器基于 JDK `HttpClient` 实现，如果更换底层客户端，需要相应调整执行器，但 `CallResult` 结果模型可以继续复用。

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

  需要注意，`Supplier` 应当只负责本地 HTTP 请求的构建，不应在其中提前执行其他外部操作。请求体的实际生成和发送由底层 HTTP Client 在执行请求时完成，因此请求体相关异常仍然属于请求执行阶段，需要按照实际情况判断调用结果。

### 3.4 使用示例

完成统一 HTTP 调用层的封装后，调用方就可以通过 `HttpCallExecutor` 执行 HTTP 请求，而不必直接处理底层 `HttpClient` 的响应和异常。

以下示例以 Spring 项目为例，使用 Spring 容器管理相关组件；如果不使用 Spring，也可以通过普通对象创建和构造器注入完成相同的组合。

#### 创建 HTTP 调用执行器

首先，在 HTTP 配置类（例如 `HttpClientConfig`）中创建并配置底层 `HttpClient`，再将其注入 `HttpCallExecutor`：

```java
@Configuration
public class HttpClientConfig {

    @Bean
    public HttpCallExecutor httpCallExecutor() {
        HttpClient httpClient = HttpClient.newBuilder()
                .connectTimeout(Duration.ofSeconds(5))
                .build();

        return new HttpCallExecutor(httpClient);
    }
}
```

这里将连接超时时间设置为 5 秒，并将创建好的 `HttpClient` 注入执行器。实际项目中，可以根据业务需要配置请求超时、代理、重定向等参数，并复用同一个 `HttpClient` 实例。

#### 定义具体的 HTTP 接口

接下来，在具体的 HTTP 接口调用类（例如 `UserClient`）中，通过 `HttpCallExecutor` 发起请求。以查询用户信息为例：

```java
@Component
public class UserClient {

    private final HttpCallExecutor executor;

    public UserClient(HttpCallExecutor executor) {
        this.executor = executor;
    }

    public CallResult<HttpResponse<byte[]>> queryUser(String userId) {
        return executor.execute(() ->
                HttpRequest.newBuilder()
                        .uri(URI.create(
                                "https://example.com/api/users/" + userId))
                        .timeout(Duration.ofSeconds(10))
                        .GET()
                        .build()
        );
    }
}
```

每个接口仍然需要定义自己的请求构建逻辑，例如查询用户和创建用户可以分别定义不同的方法，但都复用同一个 `HttpCallExecutor`，不需要重复编写请求执行和异常转换逻辑。

#### 在业务层处理响应

最后，在业务调用方（例如 `UserService`）中调用接口，并处理返回的 HTTP 响应：

```java
@Service
public class UserService {

    private final UserClient userClient;

    public UserService(UserClient userClient) {
        this.userClient = userClient;
    }

    public User queryUser(String userId) {

        CallResult<HttpResponse<byte[]>> result =
                userClient.queryUser(userId);

        HttpResponse<byte[]> response = result.requireCompleted();

        int statusCode = response.statusCode();
        String body = new String(
                response.body(),
                StandardCharsets.UTF_8
        );

        // 根据 HTTP 状态码、响应体及接口约定判断业务结果
        if (statusCode != 200) {
            throw new RuntimeException("用户查询接口调用异常：" + body);
        }

        // 此处省略响应体解析，返回业务对象
        return parseUser(body);
    }
}
```

这里以 HTTP 200 作为接口成功的判断条件，仅用于演示业务层如何根据 HTTP 状态码和响应内容判断业务结果。实际项目中，应根据具体接口约定确定哪些状态码代表业务处理成功。

通过这种方式，接口调用类负责构建请求并执行调用，`CallResult` 负责封装调用结果和提供统一的结果提取方法，而业务层负责解析 HTTP 响应并判断业务结果。这样既减少了独立处理类，也避免了每个业务接口重复编写状态判断逻辑。

#### 不同调用结果的后续处理

需要注意的是，在当前示例中，`requireCompleted()` 将 `FAILED` 和 `UNKNOWN` 分别转换为异常向上抛出，但两者的后续处理方式有所不同：

- **FAILED**：能够确认请求数据尚未发送到服务端，因此在排除故障后，可以直接重新发起请求。
- **UNKNOWN**：无法确认远端操作是否已经执行，需要结合具体业务采取进一步的处理措施，常见方式包括：
  - **状态查询**：通过业务请求 ID、交易流水号等唯一标识，调用远端查询接口，确认之前的请求是否已经执行。这要求服务端提供相应的状态查询能力，并能够根据约定的业务标识查询操作结果。
  - **幂等重试**：如果接口支持幂等键，可以使用原来的幂等键重新发起请求，避免重复请求产生额外的业务影响。这需要服务端正确实现幂等机制，确保相同幂等键对应的重复请求不会重复执行业务操作。
  - **补偿处理**：在涉及多个业务步骤的场景中，如果部分操作已经执行，而后续流程未能完成，可以根据实际执行状态和业务规则，执行相应的补偿或恢复操作。

其中，状态查询用于确认远端执行结果，幂等机制用于保证重复提交的安全性，补偿机制则用于处理业务流程中的不一致或未完成状态。这些方式并不互相排斥，具体采用哪种方式，需要根据接口能力和业务场景决定。重试次数、状态查询策略以及补偿流程也应由业务层负责，而不是统一 HTTP 调用层的职责。

通过以上示例可以看出，统一 HTTP 调用层将底层请求执行与调用结果识别封装起来，使不同接口能够复用统一的请求执行和结果处理逻辑，同时保留业务层对 HTTP 响应及后续业务处理的自主控制能力。

## 4. 总结

本文从 HTTP 请求—响应模型出发，分析了 HTTP 调用过程中可能遇到的不同情况，并将调用结果划分为 `COMPLETED`、`FAILED` 和 `UNKNOWN` 三种状态。

### 4.1 HTTP 调用结果分类

这三种状态描述的是 HTTP 通信层面的执行结果，而不是业务操作的成功与失败。

- **COMPLETED**：客户端已经完整接收到 HTTP 响应。至于业务是否成功，还需要业务层结合 HTTP 状态码、响应体和接口约定进行判断。
- **FAILED**：能够确认请求数据尚未发送到服务端，可以在排除故障后重新发起请求。
- **UNKNOWN**：无法确认请求是否已经发送，或服务端是否已经执行操作，需要结合幂等性、状态查询等机制谨慎处理。

### 4.2 统一 HTTP 调用层

在实现层面，本文基于 JDK `HttpClient` 封装了统一的 HTTP 调用层，主要包含三个组件：

- **CallStatus**：定义 `COMPLETED`、`FAILED` 和 `UNKNOWN` 三种调用状态。
- **CallResult**：统一承载调用状态、HTTP 响应和异常信息。
- **HttpCallExecutor**：负责执行 HTTP 请求，并根据执行情况将结果转换为统一的 `CallResult`。

通过这层封装，业务接口不再需要重复处理底层 HTTP 响应和通信异常，可以将更多精力放在业务结果判断和后续处理上。

### 4.3 设计价值与边界

需要注意，统一 HTTP 调用层并不能消除网络通信中的不确定性，也不能代替业务层的可靠性设计。它的核心价值在于明确 HTTP 调用结果的边界，为上层提供一致的结果表达。

在此基础上，业务层可以根据不同的调用结果采取相应策略：对于 `FAILED`，排除故障后可以重新发起请求；对于 `UNKNOWN`，则需要结合幂等性、状态查询、补偿等机制谨慎处理。这样，重试等后续处理就不再只是简单地根据异常类型做判断，而是建立在对调用结果更清晰的认识之上。