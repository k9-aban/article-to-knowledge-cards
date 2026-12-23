# Idempotency Is About the Final State

An HTTP operation is idempotent when sending the same request multiple times has the same effect on server state as sending it once. It does not promise that every call returns the same response. After a DELETE succeeds, a retry may return 404 Not Found even though the resource is still deleted. The final state matches the result of one successful DELETE, which is why "same effect" is a better summary than "same reply."

Safe and idempotent answer different questions. A safe method does not change server state; in HTTP, GET and HEAD are safe. An idempotent method may change state, but repeating the request leaves the final state as it was after the first request. PUT and DELETE are idempotent but not safe. POST is neither guaranteed safe nor guaranteed idempotent. A particular POST endpoint can be designed to be idempotent, but clients must not assume that from the method name alone.

Understanding a method's semantics does not by itself protect an operation with visible side effects. When an endpoint creates an order or charges a card, a common server-side technique is an idempotency key. The client generates a unique key for one logical operation and sends that same key on every retry of the operation. The server associates the key with the operation's result. If a request arrives with a key that is already stored, the server returns the stored result without performing the side effects again.

A key only works if the server detects its misuse. If the same key arrives with a different request payload, the server should reject the request instead of returning the earlier operation's result. Otherwise one operation's stored reply could be mistaken for the outcome of another. Likewise, the client must not reuse one key for two separate purchases: the key identifies one logical operation, not one user or one day.

## Common shortcut

A team might say, "Our PUT endpoint is idempotent, so every retry is harmless." That skips two distinctions. A repeated request can preserve the final state while returning a different status code. And an operation such as creating a new order needs a mechanism that recognizes duplicates rather than merely relying on the HTTP method name. The same point applies to DELETE: one retry may report "not found," yet the resource remains gone. In short, idempotency is about the final state, not about getting the same reply every time.

[Sidebar: The team's office moved to the third floor in May, and the new meeting room has a large window.]
