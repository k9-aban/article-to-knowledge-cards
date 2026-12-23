# 知识卡片

> 来源：Idempotency Is About the Final State｜共 4 张

## 卡片 1
**标题**：HTTP idempotency is about the final server state, not the reply
**核心知识**：An HTTP operation is idempotent when sending the same request multiple times has the same effect on server state as sending it once; it does not promise that every call returns the same response.
**简明解释**：What matters is the effect on state: the final state matches the result of one successful request, even if a later call reports a different outcome.
**例子或自测问题**：例子：After a DELETE succeeds, a retry may return 404 Not Found even though the resource is still deleted.

## 卡片 2
**标题**：Safe and idempotent methods answer different questions
**核心知识**：A safe HTTP method does not change server state, whereas an idempotent method may change state but repeating the request leaves the final state as it was after the first request.
**简明解释**：GET and HEAD are safe. PUT and DELETE are idempotent but not safe, while POST is neither guaranteed safe nor guaranteed idempotent. A particular POST endpoint can be designed to be idempotent, but clients must not assume that from the method name alone.
**例子或自测问题**：自测：How does a safe method differ from an idempotent method? 参考答案：A safe method does not change server state; an idempotent method may change state, but repeating the request leaves the final state as it was after the first request.

## 卡片 3
**标题**：An idempotency key protects visible side effects by tying all retries to one logical operation
**核心知识**：An idempotency key protects an operation with visible side effects by identifying one logical operation across all its retries.
**简明解释**：The client generates a unique key for that logical operation and sends the same key on every retry. The server associates the key with the operation's result; if a request arrives with a key that is already stored, the server returns the stored result without performing the side effects again.
**例子或自测问题**：自测：What should the server do when a request arrives with an idempotency key that is already stored? 参考答案：It should return the stored result without performing the side effects again.

## 卡片 4
**标题**：An idempotency key is valid only for one logical operation and matching payload
**核心知识**：An idempotency key identifies one logical operation, so the client must not reuse it for two separate purchases, and the server should reject a request carrying the same key with a different payload.
**简明解释**：The key is not scoped to one user or one day. Returning the earlier stored result for a different payload could let one operation's stored reply be mistaken for the outcome of another.
**例子或自测问题**：自测：A client wants to use one idempotency key for two separate purchases. Is that valid, and what should the server do if the same key arrives with a different payload? 参考答案：No; the key identifies one logical operation, not one user or one day. The server should reject the request instead of returning the earlier operation's result.
