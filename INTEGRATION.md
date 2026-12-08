# Backend integration notes

The frontend is intentionally dependency-free and contained in index.html. These are suggested integration points, not an agreed API contract.

## Agent-driven UI

The `registry` maps block types to rendering functions: graph, curve, roc, compare, features, dataset, stationarity, risk and monitor. `setBlocks(arr)` renders a selected list of these components in the workspace. The current `command(raw)` dispatcher uses local pattern matching. Replace it with requests to the actual agent, which can return validated block descriptors (for example, `[{"type":"curve","run":"v1"},{"type":"roc","run":"v1"}]`). Validate block types and run IDs before rendering. Render structured data rather than arbitrary backend HTML.

## Experiments and artifacts

Replace the illustrative models and artifacts arrays with backend-provided experiment records. Use stable run IDs and parent relationships for experiment lineage. Adapt graph() to render the actual experiment graph instead of the fixed two-branch demo. train() currently uses a timer; replace it with real job initiation and status updates (polling or event streaming, according to the backend). Use actual artifact metadata and results for curves, AUC, feature analysis, and reports. Preserve earlier runs and use the same validation split when comparing models. Keep the final holdout separate.

## Strategy deployment and monitoring

Connect saveModel(), approve(), deploy(), pause(), recovery() and resume() to authenticated server operations. The current DEMO code and status changes are local placeholders only. Enforce authorization, explicit approval tied to the model version, simulation-only scope and recovery checks on the server. Read verified TradeStation status from the backend; do not infer that an order or deployment succeeded from UI state alone.

## Telegram and voice

Configure the Mini App entry URL in Telegram and integrate the Telegram Web App SDK as needed. Validate Telegram initData on the server; do not trust client-supplied identity. Connect the agent command dispatcher to the backend. The optional browser speech recognition fills the command field for user review before submission; retain a text fallback for unsupported WebViews. No Telegram SDK or bot connection is present in this prototype.

## UX and testing

Replace the simulated training stages with genuine job status messages. Maintain loading, error and success feedback and prevent duplicate submissions. Test on iOS and Android Telegram WebViews, as well as normal browsers. Confirm speech recognition support, navigation, branching, artifact retrieval, deployment approval and recovery using the integrated backend.
