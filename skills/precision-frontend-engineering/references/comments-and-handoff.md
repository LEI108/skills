# Code explanation, product copy, and developer diagnostics

Use this reference for comments, feature docs, thrown messages, user-visible feedback, or a requested delivery note in an API-backed feature. These standards apply to durable artifacts and product output, not to ordinary discussion with the developer.

## Comments and feature documentation

Explain business/technical facts, non-obvious reasons, contract sources, units, or temporary constraints and their cutover condition. Prefer clear identifiers when a comment would only narrate syntax. Update explanations made obsolete by this change.

Write text that stands alone without the chat transcript. Record a necessary temporary proposal neutrally; do not embed the assistant's thought process, personal promises, or references such as “as you just asked” in source or feature docs. Useful TODOs and decision records may remain when they identify a real pending action.

For example, a necessary temporary-data comment may say “开发数据用于验证分页；接口接入后移除。” This is an example of purpose and cutover, not a required sentence or a reason to comment every fixture.

## Product messages and thrown errors

Follow the product's language and existing error/notification mechanism. Explain the outcome and an appropriate next step without exposing wiring, mock replacement, fallback decisions, or the developer conversation.

Use a backend business message only when the API/product convention identifies it as suitable for display. Raw exception text, stack traces, transport details, and arbitrary backend diagnostics are not automatically user-facing copy. A failed operation must remain visibly failed; calm language must not turn it into apparent success.

Keep thrown errors and API methods consistent with the project's error contract. Shared request code should not gain ad hoc toasts, broad catches, or rewritten errors merely to enforce these wording rules; adapt the message at the owner already responsible for presentation.

For example, a retryable load failure may use the project's equivalent of “数据加载失败，请稍后重试。” Preserve more specific actionable business messages when they are defined and appropriate.

## Developer diagnostics and delivery notes

Keep necessary diagnostic facts in the established development/error-reporting channel, with the project's sensitive-data controls. Do not mix internal diagnostics into product notifications or add a logging framework for this task.

For requested copyable patches or contract notes, identify the file and relevant behavior, and include only the assumptions, temporary values, cutover work, and verification limits the recipient needs. Use the requested response or an existing note; no fixed template or new handoff file is required.
