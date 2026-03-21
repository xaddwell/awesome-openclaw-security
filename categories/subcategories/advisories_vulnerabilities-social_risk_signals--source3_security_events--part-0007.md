# GitHub Security Event Records（GitHub 安全事件记录）

6001. [Agent loses context of owner's outbound messages in DM conversations](https://github.com/openclaw/openclaw/issues/32060)

6002. [Fix typo in WeChat mention in README.md](https://github.com/openclaw/openclaw/pull/32770)

6003. [\[Feature\]: Suggestion for scheduled task, WebHook URL function](https://github.com/openclaw/openclaw/issues/32932)

6004. [feat: add readOnlyPaths for filesystem tools](https://github.com/openclaw/openclaw/pull/31745)

6005. [feat\(agents\): add @import directives for workspace bootstrap MD files \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30641)

6006. [fix\(model-selection\): Explicitly enabling API call for gpt-5.3-codex](https://github.com/openclaw/openclaw/pull/27251)

6007. [feat\(tts\): expose full OpenAI speech API config options and streaming support \(clean replacement of 30796\)](https://github.com/openclaw/openclaw/pull/32278)

6008. [Agents: fix Save button disabled when agent not in config list](https://github.com/openclaw/openclaw/pull/32830)

6009. [Matrix: fix KeyedAsyncQueue import](https://github.com/openclaw/openclaw/pull/32826)

6010. [Security: enforce ACP sandbox inheritance for sessions spawn](https://github.com/openclaw/openclaw/pull/32254)

6011. [cron: resolve store path at call time to respect --profile](https://github.com/openclaw/openclaw/pull/31610)

6012. [fix: skills.entries. .enabled](https://github.com/openclaw/openclaw/pull/32810)

6013. [feat\(context-pruning\): add file block awareness to softTrim](https://github.com/openclaw/openclaw/pull/32750)

6014. [fix\(failover\): treat HTTP 529 \(Anthropic overloaded\) as failover-eligible](https://github.com/openclaw/openclaw/pull/28512)

6015. [session-lock: add regression test for dead-PID stale lock reclamation](https://github.com/openclaw/openclaw/pull/32805)

6016. [Skills: enabled: true overrides requires.bins check](https://github.com/openclaw/openclaw/pull/32789)

6017. [fix: add Matrix auto-thread-id injection for same-room replies](https://github.com/openclaw/openclaw/pull/32783)

6018. [Agents: gracefully skip compaction when no real conversation messages](https://github.com/openclaw/openclaw/pull/32778)

6019. [docs\(telegram\): clarify defaultAccount behavior for multi-account](https://github.com/openclaw/openclaw/pull/32690)

6020. [fix\(memory\): broaden temporal decay regex to match dates in subdirs and suffixes](https://github.com/openclaw/openclaw/pull/32771)

6021. [fix\(telegram\): warn when accounts.default is missing in multi-account setup](https://github.com/openclaw/openclaw/pull/32544)

6022. [fix: resolve Cron + isolated session + Feishu announce message failed](https://github.com/openclaw/openclaw/pull/32755)

6023. [nextcloud-talk plugin: EADDRINUSE crash loop due to premature startAccount promise resolution](https://github.com/openclaw/openclaw/issues/19854)

6024. [remove recommendation for Claude Code auth token due to risk](https://github.com/openclaw/openclaw/pull/25266)

6025. [PR](https://github.com/openclaw/openclaw/pull/32747)

6026. [Matrix channel: replies in same room don't resolve thread ID \(auto-injection missing\)](https://github.com/openclaw/openclaw/issues/32744)

6027. [fix\(message-tool\): include other configured channels in tool description](https://github.com/openclaw/openclaw/pull/20840)

6028. [fix\(cli\): keep update/status json stdout machine-readable](https://github.com/openclaw/openclaw/pull/24368)

6029. [CI: fix typecheck regressions and Docker install-smoke path](https://github.com/openclaw/openclaw/pull/31563)

6030. [Fix exec heartbeat wake scoping to prevent cross-agent fan-out](https://github.com/openclaw/openclaw/pull/31729)

6031. [fix\(skills\): scope skill-command APIs to respect agent allowlists](https://github.com/openclaw/openclaw/pull/31497)

6032. [fix\(gateway\): let non-GET requests fall through controlUi routing when basePath is set](https://github.com/openclaw/openclaw/pull/32311)

6033. [Fix: sync systemd unit version on gateway restart](https://github.com/openclaw/openclaw/pull/25366)

6034. [fix\(webchat\): bind message per request to avoid reply-to-previous-message \( 32296\)](https://github.com/openclaw/openclaw/pull/32710)

6035. [fix: resolve Return Msg: InternalError.Algo.DataInspectionFailed](https://github.com/openclaw/openclaw/pull/32687)

6036. [\[Bug\]: \[Bug\] 2026.3.1: Compiled gateway bundle reorders handlePluginRequest after canvasHost, causing 405 for plugin...](https://github.com/openclaw/openclaw/issues/32682)

6037. [fix\(plugins\): export provider dispatcher subpath \( 25057\)](https://github.com/openclaw/openclaw/pull/32660)

6038. [fix: skip non-existent directories in doctor --fix service PATH \( 32448\)](https://github.com/openclaw/openclaw/pull/32652)

6039. [Diffs: Migrate tool usage guidance from before prompt build to a plugin skill](https://github.com/openclaw/openclaw/pull/32630)

6040. [bug: Workaround for QMD upstream bug](https://github.com/openclaw/openclaw/pull/27028)

6041. [\[Bug\] SIGUSR1 restart on Windows creates orphaned process when running as Scheduled Task](https://github.com/openclaw/openclaw/issues/23509)

6042. [docs\(zh-CN\): add trusted-proxy-auth placeholder page](https://github.com/openclaw/openclaw/pull/30211)

6043. [chore: Updated Brave documentation](https://github.com/openclaw/openclaw/pull/26860)

6044. [security\(line\): synthesize auth boundary hardening for webhook and replay paths](https://github.com/openclaw/openclaw/pull/32545)

6045. [fix: LINE webhook acknowledges events before processing and drops failur](https://github.com/openclaw/openclaw/pull/18777)

6046. [fix\(line\): dedupe webhook message replays by message id \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30584)

6047. [security\(line\): dedupe replayed webhook events by webhookEventId](https://github.com/openclaw/openclaw/pull/26047)

6048. [fix\(gateway\): skip gateway auth for LINE webhook routes](https://github.com/openclaw/openclaw/pull/31990)

6049. [security: fail closed when LINE webhook secret is missing](https://github.com/openclaw/openclaw/pull/17593)

6050. [security\(line\): fail closed group allowlist against DM pairing store](https://github.com/openclaw/openclaw/pull/25978)

6051. [line: prevent DM pairing entries from authorizing groups](https://github.com/openclaw/openclaw/pull/26683)

6052. [security\(line\): scope pairing-store auth to accountId](https://github.com/openclaw/openclaw/pull/26701)

6053. [security\(line\): synthesize strict LINE auth boundary hardening](https://github.com/openclaw/openclaw/commit/dbccc73d7a1b6681c96c1f513ca42646755a0cae)

6054. [Feishu: wire inbound message debounce](https://github.com/openclaw/openclaw/pull/31548)

6055. [Plugin loader hardlink check \(nlink 1\) breaks Bun installations](https://github.com/openclaw/openclaw/issues/28650)

6056. [feat\(compaction\): structured summary template for safeguard mode](https://github.com/openclaw/openclaw/pull/14330)

6057. [fix\(line\): set CommandAuthorized to enable slash commands](https://github.com/openclaw/openclaw/pull/27035)

6058. [LINE: classify M4A voice downloads as audio](https://github.com/openclaw/openclaw/pull/32240)

6059. [fix\(line\): classify LINE M4A voice payloads as audio](https://github.com/openclaw/openclaw/pull/29785)

6060. [fix\(line\): download file-type inbound media](https://github.com/openclaw/openclaw/pull/29509)

6061. [feat\(line\): support rich message directives in text](https://github.com/openclaw/openclaw/pull/21482)

6062. [LINE: send processed flex messages before template in mixed rich replies \( 17308\)](https://github.com/openclaw/openclaw/pull/24475)

6063. [\[Bug\]: Docker base images use mutable tags instead of SHA-pinned digests](https://github.com/openclaw/openclaw/issues/7731)

6064. [fix\(security\): add missing entries to environment variable blocklist](https://github.com/openclaw/openclaw/pull/22756)

6065. [docs: comprehensive cron system study for portability reference](https://github.com/openclaw/openclaw/pull/22764)

6066. [docs\(gateway\): add secrets providers guide \(env/keyring/1Password/cloud\)](https://github.com/openclaw/openclaw/pull/22765)

6067. [Feature Request: Avoid storing images as Base64 in session transcripts](https://github.com/openclaw/openclaw/issues/21435)

6068. [Allow opt-in override for host networking in sandbox config](https://github.com/openclaw/openclaw/issues/19827)

6069. [chore: dedupe map key fields in cache/registry entries](https://github.com/openclaw/openclaw/pull/23818)

6070. [\[Bug\]: Telegram webhook mode allows unauthenticated update injection when webhookSecret is omitted](https://github.com/openclaw/openclaw/issues/13116)

6071. [feat\(webchat\): ChatGPT-style multi-chat threads with generated titles](https://github.com/openclaw/openclaw/pull/22798)

6072. [Post-compaction audit fires for non-existent workspace files \(WORKFLOW AUTO.md\)](https://github.com/openclaw/openclaw/issues/21480)

6073. [fix: parameterize magic numbers in ensureA2uiReady \(issue 22745\)](https://github.com/openclaw/openclaw/pull/22807)

6074. [google-shared.js: thinking blocks without valid thoughtSignature crash with 'thinking.signature: Field required'](https://github.com/openclaw/openclaw/issues/22840)

6075. [fix: disable nav group collapse toggle when active tab is in group](https://github.com/openclaw/openclaw/pull/22863)

6076. [\[Bug\]: Telegram messages silently lost across all streamMode settings \(off/partial/block\) — tool error dispatch race...](https://github.com/openclaw/openclaw/issues/19001)

6077. [feat\(msteams\): add resumable upload sessions with retry and range-aware resume](https://github.com/openclaw/openclaw/pull/22884)

6078. [adds helm deploy](https://github.com/openclaw/openclaw/pull/22891)

6079. [\[Bug\]: \[Windows\] exec returns empty output — commands run successfully but stdout never returned](https://github.com/openclaw/openclaw/issues/21690)

6080. [fix\(browser\): resolve symlinks in upload path validation](https://github.com/openclaw/openclaw/pull/22910)

6081. [fix: Use agent's configured workspace when spawned as subagent](https://github.com/openclaw/openclaw/pull/22917)

6082. [fix\(slack\): parse generic attachment text for inbound events](https://github.com/openclaw/openclaw/pull/22942)

6083. [Windows security audit false-positive: NT AUTHORITY\\\\SYSTEM rendered garbled \(SYSTEM\) - perms writable stays CRITICAL](https://github.com/openclaw/openclaw/issues/16150)

6084. [Session path validation error in Telegram debounce flush \(2026.2.13\)](https://github.com/openclaw/openclaw/issues/16266)

6085. [Session lock not released after gateway restart \(SIGUSR1/SIGTERM\)](https://github.com/openclaw/openclaw/issues/17547)

6086. [\[Bug\]: Signal groups configuration rejected by schema validation](https://github.com/openclaw/openclaw/issues/18635)

6087. [fix\(config\): add modelByChannel to allowed channels keys](https://github.com/openclaw/openclaw/pull/22998)

6088. [process-respawn: missing XPC SERVICE NAME in supervisor detection causes launchd thrash loop](https://github.com/openclaw/openclaw/issues/20536)

6089. [Node host hangs after printing PATH, never attempts Gateway connection](https://github.com/openclaw/openclaw/issues/21689)

6090. [docs: fix typo 'assistent' → 'assistant' in antipatterns.md](https://github.com/openclaw/openclaw/pull/23171)

6091. [fix\(discord\): pass statusReactions emojis and timing config to controller](https://github.com/openclaw/openclaw/pull/23182)

6092. [\[Bug\]: Anthropic Model ID Not Normalized in Isolated Sessions](https://github.com/openclaw/openclaw/issues/15020)

6093. [fix\(bluebubbles\): key debounce by chat+sender instead of messageId](https://github.com/openclaw/openclaw/pull/23483)

6094. [feat\(browser\): add custom userDataDir support for Chrome profiles](https://github.com/openclaw/openclaw/pull/23189)

6095. [add AgentCommandOpts type](https://github.com/openclaw/openclaw/pull/23225)

6096. [fix\(msteams\): proactive messaging, EADDRINUSE fix, tool status, adaptive cards](https://github.com/openclaw/openclaw/pull/23226)

6097. [Inbound WhatsApp messages fail: session file path stored as absolute instead of relative](https://github.com/openclaw/openclaw/issues/15152)

6098. [Multi-agent session path validation fails with absolute paths \(2026.2.12\)](https://github.com/openclaw/openclaw/issues/15155)

6099. [Multi-agent Discord: Session file path validation fails due to missing agentId in dispatch paths \(2026.2.12\)](https://github.com/openclaw/openclaw/issues/15213)

6100. [fix\(telegram\): account named "default" silently breaks inbound polling](https://github.com/openclaw/openclaw/pull/23238)

6101. [\[Bug\]: Multi-agent Slack accounts — "Session file path must be within sessions directory"](https://github.com/openclaw/openclaw/issues/15216)

6102. [\[Bug\]: Control UI Insecure Auth Bypass Allows Token-Only Auth Over HTTP](https://github.com/openclaw/openclaw/issues/20683)

6103. [Multi-agent: resolveSessionFilePath missing agentId causes 'Session file path must be within sessions directory' for...](https://github.com/openclaw/openclaw/issues/15245)

6104. [fix\(whatsapp\): include LID in implicit mention detection for group replies](https://github.com/openclaw/openclaw/pull/23251)

6105. [fix\(providers\): disable developer role for zhipu provider and bigmodel.cn](https://github.com/openclaw/openclaw/pull/23256)

6106. [\[Bug\]: Device Token Scope Escalation via Rotate Endpoint](https://github.com/openclaw/openclaw/issues/20702)

6107. [\[Bug\]: Hook transform cache key ignores export name, causing cross-mapping policy confusion](https://github.com/openclaw/openclaw/issues/10152)

6108. [\[Security\]: Bind loopback and auth.mode trusted-proxy not working together](https://github.com/openclaw/openclaw/issues/20073)

6109. [feat : update audio file extensions for media handling](https://github.com/openclaw/openclaw/pull/23260)

6110. [Corrupted session transcript crashes boot and cascades auth cooldown to all channels](https://github.com/openclaw/openclaw/issues/15037)

6111. [fix\(media\): prevent PDF binary injection by detecting magic bytes](https://github.com/openclaw/openclaw/pull/23262)

6112. [sessions spawn model parameter ignored - all subagents run on caller's model](https://github.com/openclaw/openclaw/issues/15137)

6113. [Regression: bind lan breaks browser tool self-connection due to 20803 security check](https://github.com/openclaw/openclaw/issues/22047)

6114. [\[Bug\]: SECURITY ERROR blocks cron/subagent operations in Docker with bind: lan](https://github.com/openclaw/openclaw/issues/21065)

6115. [WSL2 + bind: lan breaks all CLI commands with new ws:// security check](https://github.com/openclaw/openclaw/issues/21142)

6116. [CLI hard-blocks ws:// to Tailscale IPs — regression in v2026.2.19 for bind: lan users](https://github.com/openclaw/openclaw/issues/21760)

6117. [\[Bug\]: nodes tool: SECURITY ERROR blocks ws:// LAN gateway even when gateway.remote.url is configured \(v2026.2.19\)](https://github.com/openclaw/openclaw/issues/21227)

6118. [\[Bug\]: SECURITY ERROR on bind for remote access](https://github.com/openclaw/openclaw/issues/21158)

6119. [Feature Request: Allow plaintext WebSocket on private/LAN IPs \(gateway.security.allowPlaintextLan\)](https://github.com/openclaw/openclaw/issues/21799)

6120. [\[Bug\]: Discord DM "allowFrom" entries are injected into system prompt as “Owner numbers … treat as the user” \(mislead...](https://github.com/openclaw/openclaw/issues/19794)

6121. [Feature Request: Workspace File Integrity Protection](https://github.com/openclaw/openclaw/issues/19640)

6122. [feat : enhance TTY handling across utilities and CLI components](https://github.com/openclaw/openclaw/pull/23274)

6123. [fix\(control-ui\): remove stale allowInsecureAuth suggestion from error message \( 22974\)](https://github.com/openclaw/openclaw/pull/23280)

6124. [Tool errors leaking to Discord channels via session deliveryContext](https://github.com/openclaw/openclaw/issues/23282)

6125. [fix\(line\): synthesize media/auth/routing webhook regressions](https://github.com/openclaw/openclaw/pull/32546)

6126. [\[Bug\]: sonoscli Skill - Improvements to advise users on how to fix discovery failures](https://github.com/openclaw/openclaw/issues/21310)

6127. [feat : enhance memory search configuration to support Postgres with connection string and schema options](https://github.com/openclaw/openclaw/pull/23293)

6128. [fix\(security\): OC-201 Hook Transform RCE - Symlink-Safe Path Containment](https://github.com/openclaw/openclaw/pull/23294)

6129. [fix\(cli\): correct memory search help example syntax](https://github.com/openclaw/openclaw/pull/23296)

6130. [Telegram: force curl transport and typing fix](https://github.com/openclaw/openclaw/pull/23297)

6131. [feat : Enhance provider request handling: add support for sessionKey in headers and implement header template resolut...](https://github.com/openclaw/openclaw/pull/23304)

6132. [\[Bug\]: QMD boot update race condition — sessions not indexed after gateway crash/restart, no retry](https://github.com/openclaw/openclaw/issues/20001)

6133. [fix\(web-search\): hint at config validation failure in missing-key error](https://github.com/openclaw/openclaw/pull/23306)

6134. [\[Bug\]: Config migration on upgrade resolves ${ENV VAR} references to plaintext values](https://github.com/openclaw/openclaw/issues/23307)

6135. [fix\(browser\): accept upload paths that traverse symlinked tmp dirs](https://github.com/openclaw/openclaw/pull/23308)

6136. [feat\(cron\): add deferWhileActive to skip jobs during active sessions](https://github.com/openclaw/openclaw/pull/23431)

6137. [Feature: Inline buttons for exec approval messages in Telegram](https://github.com/openclaw/openclaw/issues/3934)

6138. [openclaw@2026.2.21-2 crashes in restricted envs when os.networkInterfaces\(\) throws \( uv interface addresses \)](https://github.com/openclaw/openclaw/issues/23437)

6139. [Support Keychain/1Password as OAuth token backend \(avoid writing refresh tokens to disk\)](https://github.com/openclaw/openclaw/issues/22447)

6140. [\[Security\]\[Feature\]: Add random IDs to external content wrapper tags](https://github.com/openclaw/openclaw/issues/10927)

6141. [Security: System Prompt: Authority Model & Destructive Actions](https://github.com/openclaw/openclaw/issues/7829)

6142. [Security: No code-level enforcement distinguishing system messages from user-crafted lookalikes \(prompt injection vec...](https://github.com/openclaw/openclaw/issues/22196)

6143. [feat\(tts\) : add per-agent TTS configuration support](https://github.com/openclaw/openclaw/pull/23455)

6144. [Security: Option to obfuscate/hash owner IDs in system prompt injection](https://github.com/openclaw/openclaw/issues/7343)

6145. [feat : add support for Anthropic server tools](https://github.com/openclaw/openclaw/pull/23469)

6146. [\[Bug\]: gateway\(action "config.patch"\) fails with SyntaxError for complex custom model profile \(e.g., NVIDIA Kimi K2.5\)](https://github.com/openclaw/openclaw/issues/21634)

6147. [\[RFC\] Security Hardening Architecture & Vulnerability Report](https://github.com/openclaw/openclaw/issues/8093)

6148. [\[Bug\]: Cron Announce Delivery to Telegram Silently Fails](https://github.com/openclaw/openclaw/issues/14743)

6149. [Critical: Default configuration provides zero isolation - users have unrestricted filesystem access and plaintext cre...](https://github.com/openclaw/openclaw/issues/7139)

6150. [\[Bug\]: ownerDisplaySecret mentioned in v2026.2.21 changelog but rejected by config schema validator](https://github.com/openclaw/openclaw/issues/22875)

6151. [\[Bug\]: Web UI Pairing Broken in 2026.2.21 — Security Fix Too Aggressive](https://github.com/openclaw/openclaw/issues/22908)

6152. [SIGUSR1 config reload does not reinitialize heartbeat schedulers for agent sessions](https://github.com/openclaw/openclaw/issues/23022)

6153. [bug\(code-signing\): signSkill/verifySkillSignature use createSign/createVerify which are incompatible with Ed25519 key...](https://github.com/openclaw/openclaw/issues/23132)

6154. [Bug: memory.qmd.paths and memory.qmd.scope.rules always flagged as changed on every config reload \(false positive res...](https://github.com/openclaw/openclaw/issues/23185)

6155. [Gateway:expose memory/ .md in agents.files RPC](https://github.com/openclaw/openclaw/pull/23566)

6156. [Gateway restart causes device pairing loop - CLI cannot approve devices](https://github.com/openclaw/openclaw/issues/22062)

6157. [Slack crash-loop: unbound app.options in registerSlackMonitorSlashCommands](https://github.com/openclaw/openclaw/issues/23209)

6158. [docs\(docker\): clarify dashboard HTTP access and allowInsecureAuth](https://github.com/openclaw/openclaw/pull/23578)

6159. [media-understanding: prefer inbound cached file before re-fetching attachment URL \(avoids SSRF false blocks\)](https://github.com/openclaw/openclaw/issues/23581)

6160. [\[Critical Bug\]: Session Isolation Leak](https://github.com/openclaw/openclaw/issues/12571)

6161. [Phase2 orchestrator](https://github.com/openclaw/openclaw/pull/23586)

6162. [\[Bug\]: OpenClaw Browser Tool Configuration Failure](https://github.com/openclaw/openclaw/issues/11631)

6163. [test\(tui\): fix mock typing in command handler tests](https://github.com/openclaw/openclaw/pull/23594)

6164. [feat : add Sarvam AI provider support with API key handling and configuration](https://github.com/openclaw/openclaw/pull/23606)

6165. [Add unit tests for openclaw-implementations/install.sh installation and rollback logic](https://github.com/openclaw/openclaw/issues/23195)

6166. [Add integration tests for install.sh backup and rollback logic](https://github.com/openclaw/openclaw/issues/23196)

6167. [merge-reactor: Follow-up for PR 22968 - Prototype pollution fix](https://github.com/openclaw/openclaw/issues/23214)

6168. [merge-reactor: Implement automated security audit for merged PRs](https://github.com/openclaw/openclaw/issues/23218)

6169. [Slash commands create sessions without persisting channel metadata, breaking elevated mode and exec policy checks](https://github.com/openclaw/openclaw/issues/22985)

6170. [fix\(msteams\): sanitize error messages sent to users \(CWE-209\)](https://github.com/openclaw/openclaw/pull/23629)

6171. [feat : implement task-based model routing based on prompt keywords and allowed tools](https://github.com/openclaw/openclaw/pull/23630)

6172. [Exec approvals allowlisting /bin/zsh in Moderate mode effectively bypasses allowlist \(2026.2.21-2\)](https://github.com/openclaw/openclaw/issues/23276)

6173. [Browser upload fails on macOS due to /tmp symlink validation](https://github.com/openclaw/openclaw/issues/22848)

6174. [fix\(agents\): stop re-resizing session history images on every turn \( 23590\)](https://github.com/openclaw/openclaw/pull/23639)

6175. [Session header exposes partial API key token to chat channels by default](https://github.com/openclaw/openclaw/issues/23310)

6176. [BlueBubbles webhook payload rejected as 'unable to parse message payload' since 2026.2.17+](https://github.com/openclaw/openclaw/issues/23275)

6177. [Bug: update status misreports versions with -N build suffix as outdated](https://github.com/openclaw/openclaw/issues/23647)

6178. [Feature Request: Discord-based approval system for remote exec commands](https://github.com/openclaw/openclaw/issues/8304)

6179. [\[Bug\]: Missing api field in custom model config silently falls back to api.anthropic.com → 401 + credential leak](https://github.com/openclaw/openclaw/issues/23332)

6180. [CLI: cron list crashes with TypeError on job.id \(should be job.jobId\)](https://github.com/openclaw/openclaw/issues/4373)

6181. [Double-compaction destroys conversation context: stale usage.totalTokens on kept messages](https://github.com/openclaw/openclaw/issues/19127)

6182. [fix\(routing\): trust binding agentId even when not in agents.list](https://github.com/openclaw/openclaw/pull/23656)

6183. [feat : implement multi-agent group chat turn-taking logic](https://github.com/openclaw/openclaw/pull/23665)

6184. [\[Security\] Bundled Skills: Developer Hostname Information Disclosure](https://github.com/openclaw/openclaw/issues/12564)

6185. [\[Feature\]: "Emergency model switching dashboard prevents OpenClaw downtime due to credit exhaustion while providing 6...](https://github.com/openclaw/openclaw/issues/23344)

6186. [fix\(security\): sanitize RPC error messages in signal and imessage clients](https://github.com/openclaw/openclaw/pull/23724)

6187. [Windows: security audit false-positive perms writable with ACL SYSTEM+owner only](https://github.com/openclaw/openclaw/issues/22573)

6188. [auth-profiles: fix round-robin broken on /new by recording selection immediately](https://github.com/openclaw/openclaw/pull/32455)

6189. [fix\(resilience\): destroy write streams on download errors](https://github.com/openclaw/openclaw/pull/23726)

6190. [fix\(memory\): add max size eviction to session manager cache](https://github.com/openclaw/openclaw/pull/23744)

6191. [\[Bug\]: Gateway local CLI stuck in pairing required loop for some commands \(devices OK, status/cron blocked\)](https://github.com/openclaw/openclaw/issues/22193)

6192. [fix\(resilience\): add timeout to unguarded fetch calls in browser subsystem](https://github.com/openclaw/openclaw/pull/23745)

6193. [\[Bug\]: Bootstrap file with undefined path crashes all agents in buildInjectedWorkspaceFiles](https://github.com/openclaw/openclaw/issues/22693)

6194. [Bug: channels.modelByChannel passes Zod schema but fails runtime Object.keys\(\) validator](https://github.com/openclaw/openclaw/issues/23328)

6195. [add function to parse .env-style content and enhance systemd service handling](https://github.com/openclaw/openclaw/pull/23750)

6196. [feat : add support for agent status reactions in Telegram messages](https://github.com/openclaw/openclaw/pull/23766)

6197. [\[Bug\]: SSRF guard bypassed by IPv4-compatible IPv6 addresses \(::127.0.0.1\)](https://github.com/openclaw/openclaw/issues/13274)

6198. [feat\(audit\): implement configurable post-compaction read audit with delivery options](https://github.com/openclaw/openclaw/pull/23807)

6199. [Telegram webhook: EADDRINUSE crash loop on restart + missing deleteWebhook on mode switch](https://github.com/openclaw/openclaw/issues/19831)

6200. [docs: add Docker pairing cross-reference to Control UI page](https://github.com/openclaw/openclaw/pull/23848)

6201. [\[Bug\]: cron and gateway function-call tools unavailable despite owner context \(2026.2.21-2\)](https://github.com/openclaw/openclaw/issues/22869)

6202. [\[Bug\]: Inconsistent credential resolution order across gateway auth resolvers](https://github.com/openclaw/openclaw/issues/23701)

6203. [fix\(session\): preserve labels and surface reset history for /new](https://github.com/openclaw/openclaw/pull/23860)

6204. [\[Security\] Information Disclosure: Prototype Chain Read via getByPath\(\) in Hook Templates](https://github.com/openclaw/openclaw/issues/20065)

6205. [fix\(status\): show actual routed model in /status overview row instead of configured default](https://github.com/openclaw/openclaw/pull/23866)

6206. [Feature Request: Pre-tool-call interceptor hook \(tool call intercept\)](https://github.com/openclaw/openclaw/issues/23265)

6207. [\[Bug\] Persistent device token mismatch on local TUI/CLI after identity wipe + gateway restart \(2026.2.21-2, macOS\)](https://github.com/openclaw/openclaw/issues/23891)

6208. [\[Bug\]: Discord Opus build failure on ARM64 Linux with Node 22](https://github.com/openclaw/openclaw/issues/23537)

6209. [Security: Prompt injection via cron event delivery channel](https://github.com/openclaw/openclaw/issues/22629)

6210. [bug: Elevated mode channel detection returns 'unknown' for telegram sessions](https://github.com/openclaw/openclaw/issues/23748)

6211. [Security: API server lacks authentication, hardcoded admin JWT](https://github.com/openclaw/openclaw/issues/22382)

6212. [\[Feature Request\] MCP Client: Native wallet signature auth \(EIP-191 / SIWE-style\) for web3 MCP servers](https://github.com/openclaw/openclaw/issues/22991)

6213. [Luna: Autonomous AI Agent built on OpenClaw - Architecture & Learnings](https://github.com/openclaw/openclaw/issues/21980)

6214. [Cron delivery does not resolve accountId from agent bindings \(multi-account Discord\)](https://github.com/openclaw/openclaw/issues/18945)

6215. [Dockerfile](https://github.com/openclaw/openclaw/pull/23940)

6216. [\[Bug\]: Command injection in schtasks batch script via unsanitized set statements](https://github.com/openclaw/openclaw/issues/18943)

6217. [security audit --fix: pre-existing .jsonl transcript files not covered \(664 permissions\)](https://github.com/openclaw/openclaw/issues/18746)

6218. [\[Feature\]: Exec allowlist — support compound shell commands \(&&, ;, \|\)](https://github.com/openclaw/openclaw/issues/19046)

6219. [\[Feature\]: add username and password + 2F for Dashboard Control UI.](https://github.com/openclaw/openclaw/issues/19902)

6220. [Docs: Add Jarvis PWA client and standardize neutral terminology](https://github.com/openclaw/openclaw/pull/23986)

6221. [Memory - Add better-sqlite3 fallback for FTS5 support on Node.js 23](https://github.com/openclaw/openclaw/pull/23990)

6222. [CLI device paired with operator.read scope only — cron list, gateway status fail with 'pairing required'](https://github.com/openclaw/openclaw/issues/21470)

6223. [feat\(matrix\): implement E2EE device verification via recovery key](https://github.com/openclaw/openclaw/pull/23997)

6224. [Feature Request: Expose chromiumArgs and browserType config fields](https://github.com/openclaw/openclaw/issues/21487)

6225. [Feature: Built-in upgrade safety with dead man's switch rollback](https://github.com/openclaw/openclaw/issues/21488)

6226. [Skills: gateway does not auto-restart after skill install or change](https://github.com/openclaw/openclaw/issues/24009)

6227. [Regression: sessions spawn broken with bind tailnet — self-connection hardcodes 127.0.0.1](https://github.com/openclaw/openclaw/issues/24011)

6228. [\[Bug\]: Infinite "Pairing Required" Loop despite valid token configuration \(CLI/TUI\)](https://github.com/openclaw/openclaw/issues/22688)

6229. [Cron任务执行时间过长时消息发送失败 - gateway pairing required](https://github.com/openclaw/openclaw/issues/24042)

6230. [Session Amnesia: Orphan detection deletes legitimate user messages](https://github.com/openclaw/openclaw/issues/12029)

6231. [Windows ACL permissions falsely flagged as mode 666 in security audit](https://github.com/openclaw/openclaw/issues/3086)

6232. [Multi-agent session path bug: resolvePathWithinSessionsDir returns absolute path instead of relative](https://github.com/openclaw/openclaw/issues/15305)

6233. [\[Bug\]: Session path validation fails for named agents in multi-agent setups](https://github.com/openclaw/openclaw/issues/15831)

6234. [Session file path validation breaks existing sessions after upgrade to 2026.2.12](https://github.com/openclaw/openclaw/issues/15967)

6235. [\[Bug\]: Non-default agents broken in 2026.2.12: "Session file path must be within sessions directory"](https://github.com/openclaw/openclaw/issues/15995)

6236. [sessions spawn with custom provider baseUrl fails - baseUrl not propagated to pi-ai](https://github.com/openclaw/openclaw/issues/6519)

6237. [\[Bug\]: macOS companion app crashes when exec approval is pending](https://github.com/openclaw/openclaw/issues/6176)

6238. [Bug: upstream pi-ai transformMessages creates orphaned toolResults after transcript-sanitize fix \( 6118\)](https://github.com/openclaw/openclaw/issues/6158)

6239. [Model resolver does not propagate provider-level properties to model objects for explicit provider configurations](https://github.com/openclaw/openclaw/issues/9904)

6240. [\[Bug\] session status tool shows cached version information after git update](https://github.com/openclaw/openclaw/issues/9105)

6241. [Gateway crashes on transient network errors \(TypeError: fetch failed\)](https://github.com/openclaw/openclaw/issues/13741)

6242. [sessions spawn/sessions send fails with "pairing required" after gateway restart](https://github.com/openclaw/openclaw/issues/24084)

6243. [fix\(update\): deterministic managed-service restart failure returns non-zero](https://github.com/openclaw/openclaw/pull/24085)

6244. [Bundle upstream-recon as default skill to reduce duplicate issues and PRs](https://github.com/openclaw/openclaw/issues/19606)

6245. [Punycode deprecation warning from transitive dependencies \(tr46, whatwg-url\)](https://github.com/openclaw/openclaw/issues/7551)

6246. [\[Bug\]: Voice-call stream token validation fails through reverse proxies \(ngrok, etc.\)](https://github.com/openclaw/openclaw/issues/10950)

6247. [MODEL CACHE silently overwrites context windows on provider conflicts \(last-write-wins\)](https://github.com/openclaw/openclaw/issues/11629)

6248. [\[Bug\]: Internal hooks never fire from embedded PI runtime \(Telegram/Discord\) due to bundler code-splitting](https://github.com/openclaw/openclaw/issues/14270)

6249. [fix\(gateway\): skip device pairing for loopback connections](https://github.com/openclaw/openclaw/pull/24114)

6250. [\[Bug\]: problems building Dockerfile on ZFS](https://github.com/openclaw/openclaw/issues/5661)

6251. [Skills: auto-restart gateway after skill install or change](https://github.com/openclaw/openclaw/pull/24124)

6252. [Remove 'suspicious' flag from legitimate skill: luma-event-manager](https://github.com/openclaw/openclaw/issues/16723)

6253. [Windows: non-atomic session store write causes race condition and session loss](https://github.com/openclaw/openclaw/issues/16516)

6254. [\[Bug\]: mina windows loop.py runtime regressions on Windows \(encoding/capture/launcher\)](https://github.com/openclaw/openclaw/issues/16506)

6255. [Shell analysis rejects literal newlines inside double-quoted strings](https://github.com/openclaw/openclaw/issues/16470)

6256. [Frontend fails to render localhost avatar URL](https://github.com/openclaw/openclaw/issues/24160)

6257. [\[Bug\]: Control UI Memory Search Query toggle can emit invalid config when query is undefined](https://github.com/openclaw/openclaw/issues/16367)

6258. [\[Bug\]: Per-agent exec-approvals config ignored for cron-triggered sessions](https://github.com/openclaw/openclaw/issues/16348)

6259. [\[Feature\]: Sandbox should present container paths as the canonical path system for agents](https://github.com/openclaw/openclaw/issues/16212)

6260. [feat\(update\): add Docker container auto-update support](https://github.com/openclaw/openclaw/pull/24229)

6261. [\[Bug\]: xec approval messages not being forwarded to Telegram despite correct configuration](https://github.com/openclaw/openclaw/issues/16184)

6262. [Cross-report: Defender quarantines gog.exe \(Bearfoos\) during OpenClaw skill install](https://github.com/openclaw/openclaw/issues/16179)

6263. [runPreparedReply does not pass agentId to resolveSessionFilePath, breaking non-main agent routing](https://github.com/openclaw/openclaw/issues/16090)

6264. [\[Bug\]: Extension relay /extension WebSocket accepts connections without token authentication](https://github.com/openclaw/openclaw/issues/16059)

6265. [docs\(zh-CN\): improve wording for bindings routing description](https://github.com/openclaw/openclaw/pull/24323)

6266. [Multi-agent Telegram binding: session file path validation fails for non-default agents](https://github.com/openclaw/openclaw/issues/16001)

6267. [Context compaction leaks content between sessions \(cross-session data bleed\)](https://github.com/openclaw/openclaw/issues/15990)

6268. [\[Bug\]: Telegram buffered handlers drop messages after transient processing errors](https://github.com/openclaw/openclaw/issues/15984)

6269. [\[Security\] Voice-Call Channel: Webhook Spoofing via Signature Bypass](https://github.com/openclaw/openclaw/issues/12541)

6270. [feat\(cron\): add built-in model routing tiers for scheduled jobs](https://github.com/openclaw/openclaw/issues/15971)

6271. [\[Bug\]: Android production build permits cleartext traffic globally](https://github.com/openclaw/openclaw/issues/15950)

6272. [Control UI renders raw EXTERNAL UNTRUSTED CONTENT tags in chat view](https://github.com/openclaw/openclaw/issues/15926)

6273. [feat: make device signature clock skew tolerance configurable \(currently hardcoded 2min\)](https://github.com/openclaw/openclaw/issues/24455)

6274. [\[Bug\]: Gateway continuously writes absolute paths to sessions.json — workaround doesn't persist \(2026.2.12\)](https://github.com/openclaw/openclaw/issues/15802)

6275. [Session path validation incorrectly rejects valid paths in 2026.2.12](https://github.com/openclaw/openclaw/issues/15777)

6276. [docs: add CLI self-discovery section to AGENTS.md template](https://github.com/openclaw/openclaw/pull/24513)

6277. [\[Bug\] Billing error message doesn't include provider/model name](https://github.com/openclaw/openclaw/issues/15719)

6278. [\[Bug\] thinking.signature: Field required — Claude thinking blocks via Antigravity proxy cause API rejection](https://github.com/openclaw/openclaw/issues/15681)

6279. [Feature: make system message stripping configurable](https://github.com/openclaw/openclaw/issues/24530)

6280. [CI: harden software supply chain \(SHA pins, Sigstore signing, Trivy, dependency review, OpenSSF Scorecard\)](https://github.com/openclaw/openclaw/issues/24531)

6281. [2026.2.12 breaks all channel handlers with legacy session paths — no migration, silent failure](https://github.com/openclaw/openclaw/issues/15678)

6282. [Sub-agent announce silently drops on first failure — no retry](https://github.com/openclaw/openclaw/issues/15549)

6283. [fix\(memory\): add contextSize config for local embeddings](https://github.com/openclaw/openclaw/pull/24591)

6284. [Fix Gemini CLI skill to use keyword argument for non-interactive mode](https://github.com/openclaw/openclaw/pull/24592)

6285. [Session context compaction deletes active session transcripts](https://github.com/openclaw/openclaw/issues/15404)

6286. [Proposal: adopt compact date-based versioning scheme \(YYMM.D.N\)](https://github.com/openclaw/openclaw/issues/24617)

6287. [UI: include all configured agents in webchat chat dropdown](https://github.com/openclaw/openclaw/pull/24641)

6288. [Cron runningAtMs flag never auto-clears after session timeout, permanently blocking cron execution](https://github.com/openclaw/openclaw/issues/18120)

6289. [fix: allow config overrides for Copilot model definitions and context windows](https://github.com/openclaw/openclaw/pull/24653)

6290. [reactionNotifications: "own" mode silently drops all reactions — recordSentMessage never called in gateway send path](https://github.com/openclaw/openclaw/issues/24679)

6291. [Sub-agent spawn fails with 'pairing required' after update to 2026.2.21-2](https://github.com/openclaw/openclaw/issues/23160)

6292. [\[Bug\]: Sub-agent spawning fails with error 1008 \(pairing required\) on Umbrel App](https://github.com/openclaw/openclaw/issues/22706)

6293. [\[Bug\]: gateway pairing required error on CLI spawn/cron manual runs \(scope-upgrade\)](https://github.com/openclaw/openclaw/issues/22275)

6294. [TUI fails with 'pairing required' after fresh onboard \(localhost\)](https://github.com/openclaw/openclaw/issues/22616)

6295. [Docs: bind Gateway SSH tunnel forward to localhost explicitly](https://github.com/openclaw/openclaw/pull/24708)

6296. [\[Bug\]: Sandbox Docker binds within agent workspace are ignored](https://github.com/openclaw/openclaw/issues/22669)

6297. [\[Bug\]: /elevated allowlist can be bypassed by matching recipient \(ctx.To\) instead of sender](https://github.com/openclaw/openclaw/issues/11022)

6298. [Agent does not resume after self-triggered gateway restart](https://github.com/openclaw/openclaw/issues/18612)

6299. [\[Bug\]: resolveSessionFilePath called without agent context in runPreparedReply, breaking Telegram for non-default agents](https://github.com/openclaw/openclaw/issues/18101)

6300. [\[Windows\] exec stdout empty due to detached:true + windowsHide:true in child process.spawn](https://github.com/openclaw/openclaw/issues/18058)

6301. [\[Bug\]: iMessage group messages treated as DMs when imsg omits is group field](https://github.com/openclaw/openclaw/issues/18645)

6302. [iMessage reply routing failure after config.patch restart \(double SIGUSR1 race condition\)](https://github.com/openclaw/openclaw/issues/18666)

6303. [Browser navigate fails for HTTPS on macOS SSH sessions \(Playwright page.goto TLS hang\)](https://github.com/openclaw/openclaw/issues/24788)

6304. [Skills: 14 Expertise + 4 Community Skills installiert und zugewiesen](https://github.com/openclaw/openclaw/issues/18011)

6305. [\[Bug\]: Web UI Config changes may trigger browser save password dialog](https://github.com/openclaw/openclaw/issues/24801)

6306. [\[Bug\]: Gateway restart/AbortError triggers full LLM-run retries \(Opus cost explosion\) + misleading “API rate limit re...](https://github.com/openclaw/openclaw/issues/17589)

6307. [\[Bug\]: Custom agents in agents.list not recognized — only main agent available](https://github.com/openclaw/openclaw/issues/17330)

6308. [WebChat /new drops label and hides reset history despite transcripts on disk](https://github.com/openclaw/openclaw/issues/23755)

6309. [Webchat: messages disappear momentarily when assistant sends text+toolCall](https://github.com/openclaw/openclaw/issues/11139)

6310. [\[Bug\]: Session file path must be within sessions directory in multi-agent Telegram setup](https://github.com/openclaw/openclaw/issues/15539)

6311. [Multi-agent: resolveSessionFilePath missing agentId causes 'Session file path must be within sessions directory'](https://github.com/openclaw/openclaw/issues/15500)

6312. [Security audit incorrectly flags claude-opus-4-6 as 'below Claude 4.5'](https://github.com/openclaw/openclaw/issues/10521)

6313. [\[BUG\] Gateway creates new sessions unexpectedly, causing total context loss — 33 session switches in 10 days](https://github.com/openclaw/openclaw/issues/8375)

6314. [\[Bug\]: openclaw doctor false positive: config permissions warning on nix symlinks](https://github.com/openclaw/openclaw/issues/11307)

6315. [exec tool returns no output on Windows - detached: true in createChildAdapter\(\) breaks stdout](https://github.com/openclaw/openclaw/issues/18085)

6316. [\[Bug\]: Exec tool returns no output on Windows PowerShell in v2026.2.15 \(regression from v2026.2.14\)](https://github.com/openclaw/openclaw/issues/18715)

6317. [memory-lancedb: Add gemini-embedding-001 to configSchema allowed models](https://github.com/openclaw/openclaw/issues/17650)

6318. [Agent workspace not added to mediaLocalRoots for message tool](https://github.com/openclaw/openclaw/issues/22718)

6319. [\[Bug\]: Exec approval delay of 3-18 minutes after gateway restart despite security full, ask off](https://github.com/openclaw/openclaw/issues/22144)

6320. [\[Bug\]: Telegram setMyCommands failed on native skill command name.](https://github.com/openclaw/openclaw/issues/18683)

6321. [\[MSTeams\] Messages after tool execution not delivered](https://github.com/openclaw/openclaw/issues/20448)

6322. [\[Bug\]: Slack file downloads save HTML instead of actual file content](https://github.com/openclaw/openclaw/issues/18642)

6323. [Message tool: Local media path is not under an allowed directory \(PR 16697 fix not working in 2026.2.21-2\)](https://github.com/openclaw/openclaw/issues/23227)

6324. [\[Bug\]: Headless Node paired but wont authorize](https://github.com/openclaw/openclaw/issues/22174)

6325. [Add webhook support for external integrations and event triggers](https://github.com/openclaw/openclaw/issues/13618)

6326. [Cron scheduler skips agentTurn jobs when gateway restarts near scheduled time](https://github.com/openclaw/openclaw/issues/12189)

6327. [Per-agent tools.exec config \(host/security/ask\) not applied when creating exec tool](https://github.com/openclaw/openclaw/issues/11832)

6328. [\[Bug\] Exec approval config has two conflicting surfaces - approvals.exec vs exec-approvals.json](https://github.com/openclaw/openclaw/issues/15047)

6329. [\[Bug\] Default sandbox config breaks file tools for non-root gateway users \(post- 4026\)](https://github.com/openclaw/openclaw/issues/20979)

6330. [\[Security\] Sub-agents bypass exec approvals for safeBins commands](https://github.com/openclaw/openclaw/issues/10992)

6331. [\[Bug\]: nodes run / system.run hangs on headless gateway even with security full, ask off](https://github.com/openclaw/openclaw/issues/17322)

6332. [\[Bug\]: Exec approval bypass via client-controlled flags in system.run](https://github.com/openclaw/openclaw/issues/8682)

6333. [WhatsApp groups: requireMention: false config not being applied](https://github.com/openclaw/openclaw/issues/4830)

6334. [\[Bug\]: Exec approval flow is fire-and-forget - tool returns immediately without waiting for user approval](https://github.com/openclaw/openclaw/issues/2402)

6335. [Security: web fetch should strip hidden text from extracted content to prevent indirect prompt injection](https://github.com/openclaw/openclaw/issues/8027)

6336. [feat\(agents\): Add helpful error message and docs for edit tool](https://github.com/openclaw/openclaw/pull/25068)

6337. [\[Bug\]: MSTeams attachment fetch follows redirects before allowlist checks \(SSRF\)](https://github.com/openclaw/openclaw/issues/11811)

6338. [\[Bug\]: channels.modelByChannel rejected by config validator as unknown channel id](https://github.com/openclaw/openclaw/issues/23084)

6339. [channels.modelByChannel missing in runtime schema; patch fails with invalid config](https://github.com/openclaw/openclaw/issues/23163)

6340. [\[Bug\] channels.discord.streaming key rejected by config validator in openclaw@2026.2.21-2](https://github.com/openclaw/openclaw/issues/23031)

6341. [\[Bug\]: OAuth 403 misclassified as rate limit → infinite cooldown loop, no CLI recovery](https://github.com/openclaw/openclaw/issues/13909)

6342. [Model configuration inconsistency - config accepts models that session status rejects](https://github.com/openclaw/openclaw/issues/10425)

6343. [Telegram handler fails with "Session file path must be within sessions directory" on 2026.2.12](https://github.com/openclaw/openclaw/issues/15161)

6344. [Feature: Auto-backup and rollback config on gateway crash](https://github.com/openclaw/openclaw/issues/18200)

6345. [\[Feature\]: allow memory search and memory get for sub-agents \(remove from SUBAGENT TOOL DENY ALWAYS\)](https://github.com/openclaw/openclaw/issues/19470)

6346. [Feature: config option to suppress gateway restart ping messages](https://github.com/openclaw/openclaw/issues/20403)

6347. [fix:Bug\]: Failed to start CLI: Error: spawn EINVAL](https://github.com/openclaw/openclaw/pull/25201)

6348. [\[Bug\]: Synchronous file I/O in session listing blocks Node.js event loop](https://github.com/openclaw/openclaw/issues/6628)

6349. [Bug: resolveSessionFilePath missing agentId breaks non-default agents \(2026.2.12\)](https://github.com/openclaw/openclaw/issues/15761)

6350. [Multi-agent Telegram binding: session path validation fails with 'Session file path must be within sessions directory'](https://github.com/openclaw/openclaw/issues/15665)

6351. [Multi-agent Slack DM: session path validation fails \(cross-agent sessionsDir mismatch\)](https://github.com/openclaw/openclaw/issues/15672)

6352. [\[Bug\]: "Session file path must be within sessions directory" 2026.2.12](https://github.com/openclaw/openclaw/issues/15237)

6353. [2026.2.12: Session path hardening breaks all message handlers \(Discord + Telegram\)](https://github.com/openclaw/openclaw/issues/15140)

6354. [\[Bug\]: resolveSessionFilePath missing agentId breaks sub-agent sessions on all channels](https://github.com/openclaw/openclaw/issues/16278)

6355. [Multi-agent Discord: session path validation fails for non-default agents](https://github.com/openclaw/openclaw/issues/15693)

6356. [docs: add release notes for OpenClaw v2026.2.23-beta.1](https://github.com/openclaw/openclaw/pull/25273)

6357. [Slack multi-agent binding: session path validation fails \(dots in thread timestamps\)](https://github.com/openclaw/openclaw/issues/17585)

6358. [Session file path becomes absolute after config.patch / gateway restart](https://github.com/openclaw/openclaw/issues/16180)

6359. [\[Bug\] 2026.2.19 upgrade breaks tool connections — missing operator.write and operator.read scopes on existing paired...](https://github.com/openclaw/openclaw/issues/23006)

6360. [\[Bug\]: exec tool on Windows returns success but commands are not executed](https://github.com/openclaw/openclaw/issues/18781)

6361. [feat\(mattermost\): add edit and delete message actions](https://github.com/openclaw/openclaw/pull/25295)

6362. [\[Bug\]: Exec tool returns empty stdout on Windows 10 native after upgrade from 2026.2.9 to 2026.2.15](https://github.com/openclaw/openclaw/issues/18965)

6363. [\[Bug\]: Control UI unusable over HTTP: missing scopes due to hardcoded scope list and scope clearing without device id...](https://github.com/openclaw/openclaw/issues/17750)

6364. [fix: apply logging redaction default when logging key absent](https://github.com/openclaw/openclaw/pull/25308)

6365. [Bug: CLI DEFAULT OPERATOR SCOPES missing read/write causes "pairing required" failures on localhost](https://github.com/openclaw/openclaw/issues/21593)

6366. [Built-in tts tool output blocked by MEDIA: parser security policy \(absolute path rejected\)](https://github.com/openclaw/openclaw/issues/14174)

6367. [feat: add model fallback support for /compact \(compaction\)](https://github.com/openclaw/openclaw/issues/14543)

6368. [security audit recommends invalid config path for iMessage dmScope](https://github.com/openclaw/openclaw/issues/11642)

6369. [\[Bug\] Pre-compaction memory flush prompt causes agents to overwrite existing memory files](https://github.com/openclaw/openclaw/issues/6877)

6370. [\[Bug\]: sandbox configurations not applied](https://github.com/openclaw/openclaw/issues/21860)

6371. [Media sandbox rejects $TMPDIR paths and telegram action path omits mediaLocalRoots](https://github.com/openclaw/openclaw/issues/24110)

6372. [exec-approvals.sock never created after v2026.2.22 update \(harden safe-bin trust\)](https://github.com/openclaw/openclaw/issues/23949)

6373. [Discord: pairing policy blocks DM commands and subagent spawn unnecessarily](https://github.com/openclaw/openclaw/issues/21796)

6374. [Telegram: delivery routed through wrong bot account after gateway restart \(multi-account race condition\)](https://github.com/openclaw/openclaw/issues/6402)

6375. [I want to contribute in the way you prefer](https://github.com/openclaw/openclaw/issues/24062)

6376. [Telegram mediaMaxMb config doesn't inherit from agents.defaults](https://github.com/openclaw/openclaw/issues/6453)

6377. [openclaw configure in 2026.2.6-3 writes redacted placeholder values to config file, destroying API keys](https://github.com/openclaw/openclaw/issues/11268)

6378. [Models: add enabled flag to provider config](https://github.com/openclaw/openclaw/pull/25415)

6379. [\[Bug\]: 紧急！会话权限漏洞！](https://github.com/openclaw/openclaw/issues/13224)

6380. [setup-token --provider anthropic succeeds but does not update auth-profiles.json](https://github.com/openclaw/openclaw/issues/13196)

6381. [Feishu: insertBlocks 400 error when content exceeds 50 blocks](https://github.com/openclaw/openclaw/issues/13174)

6382. [\[Bug\]: Device-pair extension leaks gateway credentials in chat messages](https://github.com/openclaw/openclaw/issues/13088)

6383. [feat\(voice-call\): add OpenAI Realtime full conversation mode \(STT+LLM+TTS in one WebSocket\)](https://github.com/openclaw/openclaw/pull/25465)

6384. [chore\(docker\): add BuildKit cache mounts for faster rebuilds](https://github.com/openclaw/openclaw/pull/25483)

6385. [RFC: Programmatic Job System — Oban-inspired background jobs without LLM calls](https://github.com/openclaw/openclaw/issues/12805)

6386. [fix\(agents\): truncate toolResult toolName to 200 chars at persistence boundary](https://github.com/openclaw/openclaw/pull/25519)

6387. [fix\(slack\): filter bot self-edits in message changed handler](https://github.com/openclaw/openclaw/pull/25524)

6388. [Ollama model in allowlist + catalog still rejected on spawn](https://github.com/openclaw/openclaw/issues/12674)

6389. [Memory flush: add cooldown to prevent flush loop](https://github.com/openclaw/openclaw/pull/25535)

6390. [feat\(system-prompt\): trim prompt noise, gate sections on tool availability, filter skills per agent](https://github.com/openclaw/openclaw/pull/25569)

6391. [\[Bug\]: apply patch tool allows arbitrary file write via path traversal when sandbox is disabled](https://github.com/openclaw/openclaw/issues/12173)

6392. [Discord plugin state corruption \(similar to Telegram plugin\)](https://github.com/openclaw/openclaw/issues/12196)

6393. [test\(onboard\): add daemon install test coverage for non-interactive path](https://github.com/openclaw/openclaw/pull/25580)

6394. [Ghost node blocks all exec calls after unclean disconnect](https://github.com/openclaw/openclaw/issues/11944)

6395. [fix\(loop-detection\): catch repeated exec running no-progress loops](https://github.com/openclaw/openclaw/pull/25628)

6396. [\[Bug\]: gog skill auth fails silently on headless Mac nodes — should default to file-based keyring](https://github.com/openclaw/openclaw/issues/11942)

6397. [QMD: abandon stale pendingUpdate so interval timer is not permanently blocked](https://github.com/openclaw/openclaw/pull/25637)

6398. [\[Bug\]: Webhook health endpoints always return 200 without checking dependencies](https://github.com/openclaw/openclaw/issues/11803)

6399. [\[Bug\]: HTTP API endpoints accept arbitrary session keys without ownership validation](https://github.com/openclaw/openclaw/issues/11793)

6400. [\[Bug\]: Lower-priority hooks can override higher-priority block/cancel decisions](https://github.com/openclaw/openclaw/issues/11777)

6401. [🐛 Critical Bug Fix: File Transfer OOM and 9-Minute Delays - Native Streaming Solution](https://github.com/openclaw/openclaw/issues/11769)

6402. [feat: expose headingStyle and blockquotePrefix as Telegram config options](https://github.com/openclaw/openclaw/issues/11775)

6403. [fix\(docs\): replace lagacy macOS bundle IDs](https://github.com/openclaw/openclaw/pull/25666)

6404. [Infosec Audit: 65+ P0/P1 Vulnerabilities - Strategic Planning](https://github.com/openclaw/openclaw/issues/11591)

6405. [Session Context Leakage Across Channels During Model Switching](https://github.com/openclaw/openclaw/issues/11537)

6406. [Docs: auto-reply pipeline, infra subsystem, and canvas-host are undocumented](https://github.com/openclaw/openclaw/issues/11515)

6407. [Refactor: 25 files exceed 500 LOC build limit \(top offender: memory/manager.ts at 2,355 lines\)](https://github.com/openclaw/openclaw/issues/11512)

6408. [feat\(ui\): add Memory status page](https://github.com/openclaw/openclaw/pull/25739)

6409. [cron.update fails with "unexpected property 'at'" and "must have required property 'jobId'" even after update to 2026...](https://github.com/openclaw/openclaw/issues/11075)

6410. [\[Bug\]: No plugin source code scanning at install or load time — malicious plugins execute with unrestricted shell access](https://github.com/openclaw/openclaw/issues/11030)

6411. [CLI: honor No/No auth choices in agents add wizard](https://github.com/openclaw/openclaw/pull/25787)

6412. [docs: fix pre-commit hooks installation instructions](https://github.com/openclaw/openclaw/pull/25829)

6413. [fix\(voice\): use all TTS chunks and fallback when reply is only NO REPLY](https://github.com/openclaw/openclaw/pull/25838)

6414. [feat\(cron\): run shell commands from cron without an agent](https://github.com/openclaw/openclaw/pull/25884)

6415. [Use concise user-facing text for embedded agent pre-reply failures](https://github.com/openclaw/openclaw/pull/25893)

6416. [Feature request: Dashboard UI for editing cron job payloads](https://github.com/openclaw/openclaw/issues/24169)

6417. [\[Security\]\[Third-Party\] clawdbot Channel-Router: Webhook Verification Incomplete](https://github.com/openclaw/openclaw/issues/12549)

6418. [\[Security\] BlueBubbles/Nostr/Zalo Channel: Webhook Spoofing Leading to Agent Manipulation](https://github.com/openclaw/openclaw/issues/12533)

6419. [\[Security\]\[Third-Party\] molta Auth: Bearer Token Timing Side-Channel](https://github.com/openclaw/openclaw/issues/12546)

6420. [\[Bug\]: Telegram reasoning/thinking content leaking in italic format \(regression v2026.2.22-2\)](https://github.com/openclaw/openclaw/issues/24205)

6421. [\[Security\] HTML-Gallery Skill: Stored XSS in Image Gallery](https://github.com/openclaw/openclaw/issues/12538)

6422. [\[Security\] Diagnostics-OTEL: Sensitive Data Leakage via Unredacted Export](https://github.com/openclaw/openclaw/issues/12542)

6423. [fix\(profile\): make default state paths consistently profile-aware](https://github.com/openclaw/openclaw/pull/25944)

6424. [\[Security\] Skill Loader: .skill Package Zip Slip and Supply Chain Attack](https://github.com/openclaw/openclaw/issues/12536)

6425. [Fix/docker render deploy](https://github.com/openclaw/openclaw/pull/25953)

6426. [security: memory/skill injection scanning, integrity manifest, audit log, skill migration](https://github.com/openclaw/openclaw/pull/25957)

6427. [\[Security\] Channel Webhooks: Missing Payload Schema Validation](https://github.com/openclaw/openclaw/issues/12562)

6428. [Security: No detection of encoded/obfuscated commands](https://github.com/openclaw/openclaw/issues/8592)

6429. [\[Bug\]: Post-handshake unauthorized method flood causes Gateway DoS \(no per-connection rate limiting\)](https://github.com/openclaw/openclaw/issues/20168)

6430. [\[Bug\]: Version mismatched between openclaw 2026.22.2 and gateway](https://github.com/openclaw/openclaw/issues/24230)

6431. [Add Openrouter cache control support for provider-side prompt caching.](https://github.com/openclaw/openclaw/issues/9600)

6432. [Auto-compaction fails for non-English context overflow errors](https://github.com/openclaw/openclaw/issues/22847)

6433. [\[Security\] Lobster Extension: Subprocess Residual Risk \(Mitigated\)](https://github.com/openclaw/openclaw/issues/12566)

6434. [\[Security\] Gateway authentication has no rate limiting \(CWE-307\)](https://github.com/openclaw/openclaw/issues/14137)

6435. [\[安全\] CVE-2025-12345 - Node.js 漏洞修复](https://github.com/openclaw/openclaw/issues/8580)

6436. [\[Bug\]: PLEASE set correct default for K2.5 thinking](https://github.com/openclaw/openclaw/issues/19260)

6437. [\[Security\]\[Third-Party\] skill-flow: Function Constructor Template RCE](https://github.com/openclaw/openclaw/issues/12513)

6438. [\[Security\]\[Third-Party\] skill-flow: Cron Command Injection via Scheduler](https://github.com/openclaw/openclaw/issues/12514)

6439. [\[Security\]\[Third-Party\] x402 pay: Blockchain Payment Hijacking](https://github.com/openclaw/openclaw/issues/12520)

6440. [\[Security\]\[Third-Party\] molta: Prompt Injection AI Agent Manipulation](https://github.com/openclaw/openclaw/issues/12521)

6441. [\[Security\] Cron Jobs Broadcast to All Telegram Users](https://github.com/openclaw/openclaw/issues/24254)

6442. [Security: /new session message leaks partial API key in chat](https://github.com/openclaw/openclaw/issues/24384)

6443. [\[Feature\]: Add before tool call and after tool call events to the hooks system](https://github.com/openclaw/openclaw/issues/17008)

6444. [bridge-vanguardIA](https://github.com/openclaw/openclaw/pull/26086)

6445. [\[Security\]\[Feature\]: Credential broker — separate secret storage from agent execution context](https://github.com/openclaw/openclaw/issues/14411)

6446. [Connect response should warn when scopes are silently stripped due to missing device identity](https://github.com/openclaw/openclaw/issues/17570)

6447. [Dashboard unusable: dangerouslyDisableDeviceAuth strips all scopes \(missing operator.read\)](https://github.com/openclaw/openclaw/issues/17153)

6448. [\[Bug\]: v2026.2.14: Critical Authentication Loops and Scope Validation Failures in Gateway](https://github.com/openclaw/openclaw/issues/17523)

6449. [voice-call: normalizeEvent doesn't handle call.playback.ended, breaking external TTS conversation loop](https://github.com/openclaw/openclaw/issues/17541)

6450. [\[Bug\]: Dashboard shows "Connected" and "Health OK" but "Error: missing scope: operator.read" - no data with token-onl...](https://github.com/openclaw/openclaw/issues/17095)

6451. [\[Bug\]: Control UI stops streaming; requires manual refresh \(F5\) after WS 1008 unauthorized: device token mismatch on...](https://github.com/openclaw/openclaw/issues/17353)

6452. [Discord sender metadata missing numeric user ID — agent can't match sender to owner](https://github.com/openclaw/openclaw/issues/17128)

6453. [Session corruption when falling back from Google Antigravity to Anthropic](https://github.com/openclaw/openclaw/issues/2974)

6454. [\[Bug\]: skills-remote bin probe throws unhandled AbortError every heartbeat when node security denies system.run](https://github.com/openclaw/openclaw/issues/5156)

6455. [sessions.patch model override not applied to spawned sub-agents](https://github.com/openclaw/openclaw/issues/5369)

6456. [Security: Moderate vulnerability in optional Matrix plugin dependency \(request package\)](https://github.com/openclaw/openclaw/issues/6304)

6457. [fix\(gateway\): respect dangerouslyDisableDeviceAuth for Control UI connections](https://github.com/openclaw/openclaw/pull/26241)

6458. [Replies during restart may not be delivered to original channel](https://github.com/openclaw/openclaw/issues/6917)

6459. [\[Bug\]: Voice-call WebSocket media stream endpoint lacks authentication](https://github.com/openclaw/openclaw/issues/7001)

6460. [fix: prevent typing keepalive restart after cleanup race](https://github.com/openclaw/openclaw/pull/26255)

6461. [restart-sentinel.json ENOENT noise: sentinel file not guaranteed; guidance/fix](https://github.com/openclaw/openclaw/issues/7152)

6462. [Docs/model catalog pattern](https://github.com/openclaw/openclaw/pull/26269)

6463. [fix\(telegram\): send cancel chat action when typing indicator stops](https://github.com/openclaw/openclaw/pull/26270)

6464. [WebGUI/WebSocket always disconnected \(1008\): pairing required despite trustedProxies set in 2026.x](https://github.com/openclaw/openclaw/issues/7384)

6465. [\[Bug\]: exec-approvals.sock not created on headless Linux node, causing SYSTEM RUN DENIED timeout](https://github.com/openclaw/openclaw/issues/6874)

6466. [fix: three high-impact security hardening fixes](https://github.com/openclaw/openclaw/pull/26276)

6467. [Auth: harden OAuth refresh retry path and Codex external re-sync](https://github.com/openclaw/openclaw/pull/26308)

6468. [\[AI\] Fix Android Gateway Connection Issues \(403 & Port Resolution\)](https://github.com/openclaw/openclaw/pull/26312)

6469. [test: add comprehensive coverage for safe-json](https://github.com/openclaw/openclaw/pull/26318)

6470. [security: detect secrets in inbound messages and warn via system prompt](https://github.com/openclaw/openclaw/pull/26337)

6471. [docs\(docker\): add networking note for control UI and CLI reachability](https://github.com/openclaw/openclaw/pull/26344)

6472. [mDNS server crash on SIGUSR1 restart](https://github.com/openclaw/openclaw/issues/10805)

6473. [config.patch silently uses stale in-memory config when baseHash is omitted](https://github.com/openclaw/openclaw/issues/11235)

6474. [fix: stop typing indicator after reply completes \(fixes 26309\)](https://github.com/openclaw/openclaw/pull/26350)

6475. [fixed project-number audience type fails for Workspace Add-ons](https://github.com/openclaw/openclaw/pull/26361)

6476. [\[Bug\]: Hook and plugin npm install runs lifecycle scripts without --ignore-scripts](https://github.com/openclaw/openclaw/issues/11431)

6477. [\[Bug\]: Browser Relay disconnects on navigation/refresh even with permission](https://github.com/openclaw/openclaw/issues/11675)

6478. [fix\(routing\): apply channels. .agentId when no binding matches \(fixes 26199\)](https://github.com/openclaw/openclaw/pull/26375)

6479. [fix\(memory\): DB deletion should force full session reindex](https://github.com/openclaw/openclaw/issues/11728)

6480. [\[Bug\]: Canvas authorization IP co-tenancy bypass via hasAuthorizedWsClientForIp](https://github.com/openclaw/openclaw/issues/11738)

6481. [feat\(kilocode\): add gemini 3.1 pro and claude 4.x model refs](https://github.com/openclaw/openclaw/pull/26387)

6482. [fix\(cli\): remove invalid --probe flag from gateway status advice](https://github.com/openclaw/openclaw/pull/26405)

6483. [\[Bug\]: operator.write can change node exec approval policy via node.invoke system.execApprovals.set](https://github.com/openclaw/openclaw/issues/10169)

6484. [Node exec fails with 'pairing required' despite nodes showing paired+connected \(2026.2.21-2\)](https://github.com/openclaw/openclaw/issues/23126)

6485. [Bug: WhatsApp channel fails to load - "Unrecognized key: enabled" in Zod strict schema](https://github.com/openclaw/openclaw/issues/24931)

6486. [\[Bug\]: BlueBubbles channel attachment download blocked by SSRF guard on localhost/private IP \(regression since v2026....](https://github.com/openclaw/openclaw/issues/24948)

6487. [fix\(cron\): propagate agent payload isError to cron run status](https://github.com/openclaw/openclaw/pull/26410)

6488. [\[Bug\]: Exec approval flow returns immediately without waiting for user approval \(fire-and-forget\)](https://github.com/openclaw/openclaw/issues/24904)

6489. [openclaw update SKIPPED for pnpm global installs due to symlink resolution bug](https://github.com/openclaw/openclaw/issues/22768)

6490. [Agent client retries scope-upgrade rejection without backoff, causing tight reconnect loop](https://github.com/openclaw/openclaw/issues/24777)

6491. [fix\(onboard\): clarify where Z.AI API key is persisted](https://github.com/openclaw/openclaw/pull/26454)

6492. [\[Bug\]: WhatsApp outbound and heartbeat logs persist phone numbers and message](https://github.com/openclaw/openclaw/issues/24957)

6493. [Chrome extension relay: raw gateway token rejected - HMAC derivation mismatch between extension and relay](https://github.com/openclaw/openclaw/issues/24924)

6494. [\[Bug\]: Subagent Sessions Don't Load SOUL.md, IDENTITY.md, or USER.md Files](https://github.com/openclaw/openclaw/issues/24852)

6495. [\[Bug\]: diagnostics-otel sends JSON OTLP when protobuf is configured](https://github.com/openclaw/openclaw/issues/24942)

6496. [fix\(browser\): increase timeouts and retries for browser connectivity stability](https://github.com/openclaw/openclaw/pull/26482)

6497. [Chrome extension relay loses tab after cross-origin navigation \("tab not found"\)](https://github.com/openclaw/openclaw/issues/18871)

6498. [Codex sub-agent never starts \(0 tokens\) though Codex API works directly](https://github.com/openclaw/openclaw/issues/12010)

6499. [\[Bug\]: CWD .env can redirect OPENCLAW CONFIG PATH to plugins.load.paths and execute arbitrary code via jiti](https://github.com/openclaw/openclaw/issues/11437)

6500. [\[Bug\]: CWD .env can force arbitrary dynamic import via OPENCLAW BROWSER CONTROL MODULE](https://github.com/openclaw/openclaw/issues/11434)

6501. [meta.lastTouchedAt Zod schema rejects numeric timestamps written by agent](https://github.com/openclaw/openclaw/issues/10785)

6502. [\[Bug\]: agent end events don't bridge to internal/workspace hooks](https://github.com/openclaw/openclaw/issues/10778)

6503. [CRITICAL: Weak UUID generation fallback to Math.random\(\)](https://github.com/openclaw/openclaw/issues/10646)

6504. [\[Bug\]: Race Condition in Device Auth Token Storage \(TOCTOU\)](https://github.com/openclaw/openclaw/issues/10330)

6505. [\[Bug\]: Multi-write operations in memory index lack transaction wrappers](https://github.com/openclaw/openclaw/issues/10324)

6506. [\[Bug\]: Ed25519 private key stored unencrypted in browser localStorage](https://github.com/openclaw/openclaw/issues/10294)

6507. [feat\(gateway\): scaffold models.auth RPC methods \(start/status/cancel\)](https://github.com/openclaw/openclaw/pull/26603)

6508. [fix\(sessions\): allow clearing session labels without cryptic validati…](https://github.com/openclaw/openclaw/pull/26638)

6509. [Config schema injected into every session consumes ~100k+ tokens unnecessarily](https://github.com/openclaw/openclaw/issues/9828)

6510. [feat\(webchat\): add 'New tab' button for parallel sessions](https://github.com/openclaw/openclaw/pull/26676)

6511. [Memory Search: 'database is not open' on x86 64 macOS with pnpm](https://github.com/openclaw/openclaw/issues/15319)

6512. [fix: guard export html placeholders](https://github.com/openclaw/openclaw/pull/26704)

6513. [Feat/transport abstraction phase1](https://github.com/openclaw/openclaw/pull/26724)

6514. [Slack channel plugin: add signing secret verification \(HMAC-SHA256\)](https://github.com/openclaw/openclaw/issues/32599)

6515. [openai-codex-responses: fetch\(\) ignores HTTP PROXY behind firewalls](https://github.com/openclaw/openclaw/issues/28568)

6516. [Feat/transport abstraction phase2](https://github.com/openclaw/openclaw/pull/26727)

6517. [\[Bug\]: Deprecated npm dependencies warnings on install \(v2026.2.24\)](https://github.com/openclaw/openclaw/issues/26816)

6518. [security: HTTP headers, rate limiting, CORS, console.log cleanup](https://github.com/openclaw/openclaw/pull/26769)

6519. [\[Feature\]: feishu: Cannot send local files after CVE-2026-26321 security patch](https://github.com/openclaw/openclaw/issues/27884)

6520. [Per-agent native commands override \(security: public-facing agents\)](https://github.com/openclaw/openclaw/issues/29253)

6521. [\[Security\] post-compaction-audit.ts hardcodes WORKFLOW AUTO.md — viable attack vector for persistent prompt injection](https://github.com/openclaw/openclaw/issues/27697)

6522. [\[Bug\]: Post-compaction audit requires reading WORKFLOW AUTO.md even when the file does not exist](https://github.com/openclaw/openclaw/issues/25600)

6523. [\[Bug\]: Dashboard CSP blocks Google Fonts, hamburger menu broken in 2026.2.21-2](https://github.com/openclaw/openclaw/issues/23050)

6524. [\[Feature Request\] Login System for OpenClaw \(Basic Auth/LDAP\)](https://github.com/openclaw/openclaw/issues/29302)

6525. [feat\(env\): first-class Doppler secrets manager integration](https://github.com/openclaw/openclaw/pull/26818)

6526. [feat\(browser\): make stealth flag configurable](https://github.com/openclaw/openclaw/pull/26899)

6527. [\[Feature\]: SearXNG as search provider](https://github.com/openclaw/openclaw/issues/11127)

6528. [\[Security\]\[Third-Party\] clawd Sandbox: URL Path Traversal Arbitrary File Access](https://github.com/openclaw/openclaw/issues/12522)

6529. [\[Security\]\[Third-Party\] clawdbot Core: Plaintext Storage of Credentials and Keys](https://github.com/openclaw/openclaw/issues/12525)

6530. [\[Security\]\[Third-Party\] clawdbot Plugin-Loader: Cross-Plugin Credential Leakage](https://github.com/openclaw/openclaw/issues/12527)

6531. [\[Security\]\[Third-Party\] NPM Ecosystem: Supply Chain Attack via postinstall Patches](https://github.com/openclaw/openclaw/issues/12528)

6532. [\[Security\]\[Third-Party\] molta: Missing RBAC Enabling Full API Access](https://github.com/openclaw/openclaw/issues/12530)

6533. [\[Security\]\[Third-Party\] clawd Gateway: DoS and Resource Exhaustion Attack Surface](https://github.com/openclaw/openclaw/issues/12547)

6534. [\[Security\]\[Third-Party\] clawd Session: Session Management and Data Integrity Defects](https://github.com/openclaw/openclaw/issues/12550)

6535. [\[Security\]\[Third-Party\] clawdbot OAuth: Flow Security Defects](https://github.com/openclaw/openclaw/issues/12551)

6536. [\[Security\]\[Third-Party\] clawdbot/molta: Information Disclosure via Error Messages](https://github.com/openclaw/openclaw/issues/12557)

6537. [Edit/Write tools restricted to workspace root even with tools.fs.workspaceOnly false](https://github.com/openclaw/openclaw/issues/29612)

6538. [\[Bug\]: Gateway restart with KeepAlive leaves zombie process — dual-gateway token mismatch storm](https://github.com/openclaw/openclaw/issues/29644)

6539. [Auto-reply: add Tagalog stop triggers](https://github.com/openclaw/openclaw/pull/27010)

6540. [Hostinger VPS template: Docker socket mount needed for sandbox isolation](https://github.com/openclaw/openclaw/issues/29933)

6541. [feat\(plugins\): add openclaw-claude-code community plugin](https://github.com/openclaw/openclaw/pull/27071)

6542. [Improvement/windows shell enhancement](https://github.com/openclaw/openclaw/pull/5950)

6543. [Expand spotify-player skill: full command reference + headless Linux setup guide](https://github.com/openclaw/openclaw/pull/27096)

6544. [\[Bug\]: macOS app wipes gateway.auth config when saving - should use config.patch instead of config.set](https://github.com/openclaw/openclaw/issues/4286)

6545. [Feature: Runtime prompt injection defenses](https://github.com/openclaw/openclaw/issues/4840)

6546. [docs\(skills\): fix github CLI multi-line body escaping](https://github.com/openclaw/openclaw/pull/27209)

6547. [\[Bug\]: Control UI CSP blocks Google Fonts stylesheet - style-src violation breaks UI styling](https://github.com/openclaw/openclaw/issues/25985)

6548. [Session file lock persists after SIGUSR1 restart \(config.patch\)](https://github.com/openclaw/openclaw/issues/1951)

6549. [\[Bug\]: Windows 11 installation update failed](https://github.com/openclaw/openclaw/issues/6834)

6550. [Slack: honor SLACK USER TOKEN in account resolution and audit](https://github.com/openclaw/openclaw/pull/32570)

6551. [Skills: Adds push skill/command while developing openclaw to include developer prompts](https://github.com/openclaw/openclaw/pull/25030)

6552. [Fix status/token regressions and Teams large-file uploads](https://github.com/openclaw/openclaw/pull/26712)

6553. [fix\(line\): skip gateway auth for LINE webhook route](https://github.com/openclaw/openclaw/pull/31672)

6554. [fix\(security\): prevent memory exhaustion in inline image decoding](https://github.com/openclaw/openclaw/pull/22325)

6555. [openclaw 2026.3.2](https://github.com/openclaw/openclaw/releases/tag/v2026.3.2)

6556. [Slack: downgrade unsupported native streaming fallback logs](https://github.com/openclaw/openclaw/pull/32420)

6557. [\[Feature\]: Auto-discovery of agent configurations from external workspaces](https://github.com/openclaw/openclaw/issues/32530)

6558. [fix: add session-memory hook support for Feishu provider](https://github.com/openclaw/openclaw/pull/31437)

6559. [gateway: make control-ui device-identity error actionable](https://github.com/openclaw/openclaw/pull/32522)

6560. [fix\(line\): keep startAccount promise pending to prevent restart loop](https://github.com/openclaw/openclaw/pull/24194)

6561. [fix\(line\): block monitorLineProvider until abort to prevent crash loop](https://github.com/openclaw/openclaw/pull/26990)

6562. [fix\(exec-approval\): support safe slug prefix resolution for /approve](https://github.com/openclaw/openclaw/pull/32521)

6563. [fix\(feishu\): non-blocking WS ACK and preserve full streaming card content](https://github.com/openclaw/openclaw/pull/29616)

6564. [docs: brew official formula/cask](https://github.com/openclaw/openclaw/pull/31411)

6565. [openclaw 2026.3.2-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.3.2-beta.1)

6566. [feat\(model-usage\): add Linux support and CLI installation instructions](https://github.com/openclaw/openclaw/pull/31670)

6567. [docs\(signal\): add recommended DM configuration for personal assistant use](https://github.com/openclaw/openclaw/pull/32398)

6568. [Docs: align README Node runtime requirement](https://github.com/openclaw/openclaw/pull/32410)

6569. [Fix formatting of contributor links in README](https://github.com/openclaw/openclaw/pull/31507)

6570. [fix\(docs\): standardize hyphens in canvas.md](https://github.com/openclaw/openclaw/pull/31724)

6571. [fix\(docs\): fix heading levels in oracle.md](https://github.com/openclaw/openclaw/pull/31891)

6572. [fix\(docs\): fix heading level in windows.md](https://github.com/openclaw/openclaw/pull/31904)

6573. [feat\(web-search\): add Google Custom Search Engine provider](https://github.com/openclaw/openclaw/pull/22989)

6574. [fix: doctor --fix falls back to dmPolicy pairing when allowlist has empty allowFrom](https://github.com/openclaw/openclaw/pull/32476)

6575. [macOS app blocked by Gatekeeper: 'Apple cannot check it for malicious software'](https://github.com/openclaw/openclaw/issues/19641)

6576. [feat\(chrome-extension\): group controlled tabs into red "OpenClaw" tab…](https://github.com/openclaw/openclaw/pull/32492)

6577. [fix\(queue\): restart drain when message enqueued after idle window](https://github.com/openclaw/openclaw/pull/31902)

6578. [docs: expand CLI reference for agent, health, logs, tui, dns](https://github.com/openclaw/openclaw/pull/30489)

6579. [feat\(web-search\): add Serper as a built-in search provider](https://github.com/openclaw/openclaw/pull/32441)

6580. [docs\(feishu\): Feishu docs – add verificationToken and align zh-CN with EN](https://github.com/openclaw/openclaw/pull/31555)

6581. [fix: resolve pi-tools build errors \(export assertRequiredParams, type…](https://github.com/openclaw/openclaw/pull/32475)

6582. [Feat/simplex channel](https://github.com/openclaw/openclaw/pull/30149)

6583. [fix\(feishu\): preserve block streaming text when final payload is missing](https://github.com/openclaw/openclaw/pull/30663)

6584. [fix\(telegram\): use EnvHttpProxyAgent to preserve proxy settings in global dispatcher](https://github.com/openclaw/openclaw/pull/29873)

6585. [feat\(mattermost\): add native slash command support \(refresh\)](https://github.com/openclaw/openclaw/pull/18657)

6586. [docs\(signal\): add block streaming and progressive delivery guide](https://github.com/openclaw/openclaw/pull/32396)

6587. [CI: gate Windows checks by windows-relevant scope](https://github.com/openclaw/openclaw/pull/32456)

6588. [fix\(exec\): suggest increasing timeout on timeouts \( 15741\)](https://github.com/openclaw/openclaw/pull/32401)

6589. [\[Bug\]: GGML Metal unload assertion crash on Apple Silicon when using local embeddings \(rsets- data count ! 0\)](https://github.com/openclaw/openclaw/issues/32452)

6590. [Feishu plugin: remove dependency on contact:contact.base:readonly for sender name resolution](https://github.com/openclaw/openclaw/issues/13751)

6591. [feat\(secrets\): expand SecretRef coverage across user-supplied credentials \( 29580\)](https://github.com/openclaw/openclaw/commit/806803b7efe2a8d9de7164b947eee9bb122c29df)

6592. [feat\(edit\): return current file content on mismatch](https://github.com/openclaw/openclaw/pull/32384)

6593. [fix\(ui\): add chat stream timeout guard for Control UI \( 32400\)](https://github.com/openclaw/openclaw/pull/32437)

6594. [refactor\(security\): centralize audit execution context](https://github.com/openclaw/openclaw/commit/8ac924c7691d395da0ef1d792627d7c9f09498e5)

6595. [Fix awk escape error when building docker with sandbox 32153](https://github.com/openclaw/openclaw/pull/32160)

6596. [style:Fix the issue where the config header is blocked by config-layout.](https://github.com/openclaw/openclaw/pull/29885)

6597. [fix\(docker\): correct awk quoting in Docker GPG fingerprint check \( 32153\)](https://github.com/openclaw/openclaw/pull/32411)

6598. [perf\(security\): allow audit snapshot and summary cache reuse](https://github.com/openclaw/openclaw/commit/895abc5a64506776b786b482bb2890365c6f4d3b)

6599. [fix\(ui\): clear stuck chat run on gateway disconnect \( 32400\)](https://github.com/openclaw/openclaw/pull/32429)

6600. [refactor\(security\): dedupe telegram allowlist validation loops](https://github.com/openclaw/openclaw/commit/1a0036283d815766ee05a970cf56bcf03b3d78db)

6601. [test\(security\): reduce audit fixture setup overhead](https://github.com/openclaw/openclaw/commit/7fdbf1202eb388c28b37f0ce1629221e48151905)

6602. [fix\(agents\): treat host edit tool as success when file contains newText after upstream throw \(fixes 32333\)](https://github.com/openclaw/openclaw/pull/32383)

6603. [fix: exempt format errors from auth profile cooldown](https://github.com/openclaw/openclaw/pull/18902)

6604. [fix\(sessions\): preserve idle reset timestamp on inbound metadata writes](https://github.com/openclaw/openclaw/pull/32379)

6605. [logging: add separate formatted log file \(plain text lines\)](https://github.com/openclaw/openclaw/pull/27446)

6606. [logging: add structured file log format \(prefix + original JSON\)](https://github.com/openclaw/openclaw/pull/27420)

6607. [Feat/structured formatted file logging](https://github.com/openclaw/openclaw/pull/27361)

6608. [llm-task extension: broken import path in bundled/npm installs \(2026.2.15\)](https://github.com/openclaw/openclaw/issues/19053)

6609. [Plugins: add sessionKey to session lifecycle hooks](https://github.com/openclaw/openclaw/pull/26394)

6610. [fix\(security\): pin tlon api source and secure hold music url](https://github.com/openclaw/openclaw/commit/16fd60421949e4de434465964ae4ac3452278064)

6611. [refactor\(tests\): dedupe security fix scenario helpers](https://github.com/openclaw/openclaw/commit/b17687b775c3e0f20ea320f5e554fe00e03aaebd)

6612. [fix: force supportsDeveloperRole false for non-native OpenAI endpoints](https://github.com/openclaw/openclaw/pull/29479)

6613. [Feishu: cache failing probes](https://github.com/openclaw/openclaw/pull/29970)

6614. [feat\(plugin-sdk\): Add channelRuntime support for external channel plugins](https://github.com/openclaw/openclaw/pull/25462)

6615. [fix\(hooks\): propagate run/tool IDs for tool hook correlation](https://github.com/openclaw/openclaw/pull/32360)

6616. [fix\(hooks\): preserve plugin-registered hooks across gateway startup reload](https://github.com/openclaw/openclaw/pull/26242)

6617. [feishu: honor configured default account in outbound resolution](https://github.com/openclaw/openclaw/pull/32253)

6618. [fix\(agents\): guard gemini schema properties against null](https://github.com/openclaw/openclaw/pull/32332)

6619. [feat\(discord\): add resolveTarget to Discord outbound adapter \[claude, human developer oversight\]](https://github.com/openclaw/openclaw/pull/30355)

6620. [fix: cron workspace layout and scroll behavior](https://github.com/openclaw/openclaw/pull/31166)

6621. [\[Security\] Environment variable blocklist incomplete — missing GLIBC TUNABLES, JAVA TOOL OPTIONS, etc.](https://github.com/openclaw/openclaw/issues/22681)

6622. [fix\(matrix\): use authenticated media endpoint for MSC3916 homeservers](https://github.com/openclaw/openclaw/pull/30786)

6623. [fix\(tools\): expand ~ in Edit and Write tool paths when workspaceOnly is false](https://github.com/openclaw/openclaw/pull/30936)

6624. [feat\(telegram\): expose message id and sender id in DM inbound metadata](https://github.com/openclaw/openclaw/pull/30710)

6625. [fix\(gateway\): resolve approval ID by prefix slug in ExecApprovalManager](https://github.com/openclaw/openclaw/pull/31124)

6626. [feat\(agents\): add mtime + TTL invalidation to bootstrap file cache](https://github.com/openclaw/openclaw/pull/31221)

6627. [hooks: unify registry, fix 5 systemic bugs across both hook systems](https://github.com/openclaw/openclaw/pull/30860)

6628. [fix\(tts\): use opus output format for Edge TTS on voice-bubble channels](https://github.com/openclaw/openclaw/pull/31358)

6629. [Reply: suppress NO REPLY alpha lead-fragment leaks](https://github.com/openclaw/openclaw/pull/32329)

6630. [feat: add MiniMax M2 and highspeed variants to minimax-portal-auth](https://github.com/openclaw/openclaw/pull/27774)

6631. [fix\(providers\): rename MiniMax M2.5 Lightning to M2.5 highspeed](https://github.com/openclaw/openclaw/pull/20779)

6632. [fix\(sandbox\): actionable error when Docker is missing \( 28401\)](https://github.com/openclaw/openclaw/pull/28547)

6633. [fix\(browser\): wait for CDP readiness after start to avoid PortInUseError races \( 21149\)](https://github.com/openclaw/openclaw/pull/29538)

6634. [fix: update skill scripts to use live API endpoints](https://github.com/openclaw/openclaw/pull/32340)

6635. [Feat/grok imagine skill](https://github.com/openclaw/openclaw/pull/32266)

6636. [fix\(plugins\): allow hardlinks for bundled plugins \(fixes 28175, 28404\)](https://github.com/openclaw/openclaw/pull/32119)

6637. [feat: update tlon channel/plugin to be more fully featured \( 21208\)](https://github.com/openclaw/openclaw/commit/f4682742d9d16a58058492d5cb6d2d6e372b9cef)

6638. [feat: update tlon channel/plugin to be more fully featured](https://github.com/openclaw/openclaw/pull/21208)

6639. [fix\(usage\): negative token accounting and 100% cache stats on OpenAI-format Claude relays](https://github.com/openclaw/openclaw/pull/30812)

6640. [feat\(voice-call\): add call-waiting queue for inbound Twilio calls](https://github.com/openclaw/openclaw/pull/29223)

6641. [fix\(config+tests\): support BlueBubbles allowPrivateNetwork and stabilize test reliability \(AI-assisted\)](https://github.com/openclaw/openclaw/pull/29082)

6642. [fix\(plugins\): honor agents.defaults.model.primary for plugin-dispatched replies \( 28297\)](https://github.com/openclaw/openclaw/pull/28545)

6643. [security: redact resolved API keys from models.json](https://github.com/openclaw/openclaw/pull/28645)

6644. [fix\(secrets\): default exec noOutputTimeoutMs to timeoutMs \(closes 28161\)](https://github.com/openclaw/openclaw/pull/28358)

6645. [fix\(voice-call\): verify call status with provider before loading stale calls](https://github.com/openclaw/openclaw/pull/4325)

6646. [fix\(mattermost\): stream tool status + preserve channel/thread history](https://github.com/openclaw/openclaw/pull/21694)

6647. [fix\(media\): normalize MIME kind detection for WhatsApp audio transcription](https://github.com/openclaw/openclaw/pull/32280)

6648. [fix\(config\): resolve ${VAR} in env block values before applying to process.env](https://github.com/openclaw/openclaw/pull/26489)

6649. [fix\(status\): clamp cache hit rate to 100% in status display](https://github.com/openclaw/openclaw/pull/27315)

6650. [fix\(auto-reply\): pass agent identity to outbound delivery in reply router](https://github.com/openclaw/openclaw/pull/27318)

6651. [fix\(telegram\): guard reply context text/caption against non-string values](https://github.com/openclaw/openclaw/pull/27254)

6652. [fix\(telegram\): route channel post commands through bot.command\(\) handlers](https://github.com/openclaw/openclaw/pull/27687)

6653. [fix: guard against undefined usage in Anthropic streaming response](https://github.com/openclaw/openclaw/pull/27479)

6654. [fix: preserve fallback chain for auto provider override](https://github.com/openclaw/openclaw/pull/26629)

6655. [fix\(voice-call\): retry Twilio signature verification without port in URL](https://github.com/openclaw/openclaw/pull/25140)

6656. [fix\(skills\): avoid host-only bin gating in sandbox mode](https://github.com/openclaw/openclaw/pull/29313)

6657. [fix: resolve two pre-existing TS errors blocking CI check job](https://github.com/openclaw/openclaw/pull/31868)

6658. [refactor\(ui\): name GatewayBrowserClient reconnect constants](https://github.com/openclaw/openclaw/pull/31822)

6659. [fix\(telegram\): avoid fail-closed group policy when account is active](https://github.com/openclaw/openclaw/pull/30549)

6660. [test: skip flaky workspace-paths & safe-bins tests on non-Linux/CI \(refs 7057\)](https://github.com/openclaw/openclaw/pull/7085)

6661. [refactor\(control-ui\): extract gateway reconnect timing constants \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30825)

6662. [fix\(agents\): clarify AGENTS precedence in memory recall prompt](https://github.com/openclaw/openclaw/pull/31830)

6663. [fix\(ui\): improve Agent Files editor height and resize behavior \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30870)

6664. [fix\(telegram\): preserve /models checkmark when returning to default model \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30824)

6665. [Gateway: honor message-channel header for chat completions](https://github.com/openclaw/openclaw/pull/30462)

6666. [Repo: reorganize top-level into config/, ci-configs/, infra/, meta-do…](https://github.com/openclaw/openclaw/pull/24918)

6667. [fix\(skills\): recover SKILL.md discovery when description has unescaped colon \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30873)

6668. [fix\(sessions\): persist default model identity for /models checkmark](https://github.com/openclaw/openclaw/pull/30778)

6669. [fix\(matrix\): preserve m.mentions for outbound user pings](https://github.com/openclaw/openclaw/pull/30721)

6670. [fix: include ttl in OpenRouter cache control when cacheRetention is "long"](https://github.com/openclaw/openclaw/pull/31068)

6671. [fix\(agents\): treat Anthropic 402 throttling as rate limit](https://github.com/openclaw/openclaw/pull/30508)

6672. [fix\(tui\): clamp model search rows to terminal width \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30552)

6673. [fix\(security\): detect UFW in sbin paths instead of relying on PATH](https://github.com/openclaw/openclaw/pull/31046)

6674. [fix\(matrix\): increase startup grace window from 5s to 10min](https://github.com/openclaw/openclaw/pull/31744)

6675. [fix\(exec\): append Linux sbin paths to PATH fallback](https://github.com/openclaw/openclaw/pull/30509)

6676. [fix\(matrix\): keep recent pre-restart messages after reconnect](https://github.com/openclaw/openclaw/pull/30712)

6677. [fix\(tui\): prevent /model search rows from overflowing terminal width](https://github.com/openclaw/openclaw/pull/30293)

6678. [fix\(nextcloud-talk\): use plugin-sdk abort helper export](https://github.com/openclaw/openclaw/pull/31769)

6679. [fix\(auto-reply\): sanitize stale post-compaction startup hints](https://github.com/openclaw/openclaw/pull/29323)

6680. [fix\(gateway\): honor x-openclaw-message-channel in /v1/chat/completions \(fixes 29449\)](https://github.com/openclaw/openclaw/pull/29530)

6681. [fix\(sandbox\): allow mkdirp on existing workspace directories](https://github.com/openclaw/openclaw/pull/30521)

6682. [fix: GitHub Actions not pinned to SHA digests in CI/CD workflows](https://github.com/openclaw/openclaw/pull/9474)

6683. [docs\(browser\): add high-reliability automation playbook \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30580)

6684. [config: prevent raw redaction overlap from corrupting config round-trips](https://github.com/openclaw/openclaw/pull/32174)

6685. [fix\(logging\): expand tilde for logging.file paths \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30701)

6686. [security\(discord\): scope DM pairing preflight per account](https://github.com/openclaw/openclaw/pull/26754)

6687. [security\(discord\): scope DM preflight/native pairing auth to accountId](https://github.com/openclaw/openclaw/pull/26696)

6688. [fix: post-compaction audit skips non-existent files instead of false warning](https://github.com/openclaw/openclaw/pull/29263)

6689. [fix\(agents\): treat Anthropic HTTP 402 as rate limit instead of billing](https://github.com/openclaw/openclaw/pull/30780)

6690. [fix\(agents\): expand tilde in edit and write tool paths](https://github.com/openclaw/openclaw/pull/30782)

6691. [fix\(memory\): enable FTS-only mode indexing when no embedding provider configured](https://github.com/openclaw/openclaw/pull/26964)

6692. [fix\(security\): enforce explicit ingress owner context](https://github.com/openclaw/openclaw/commit/b8b8a5f31488495c00ab96fe24b5c178569335f0)

6693. [fix\(test\): make formatNextRun test locale-agnostic](https://github.com/openclaw/openclaw/pull/31445)

6694. [fix: prevent System Owner bypass via Discord nickname spoofing](https://github.com/openclaw/openclaw/pull/32143)

6695. [hardening\(gateway\): token redaction, git guard, and rotation \(T-ACCESS-003\)](https://github.com/openclaw/openclaw/pull/32177)

6696. [Feishu: reply to topic roots](https://github.com/openclaw/openclaw/pull/29968)

6697. [security\(voice-call\): enforce exact webhook path matching](https://github.com/openclaw/openclaw/pull/25958)

6698. [fix\(docs\): fix heading levels in raspberry-pi.md](https://github.com/openclaw/openclaw/pull/32305)

6699. [fix\(image\): resolve custom provider image models via config fallback](https://github.com/openclaw/openclaw/pull/31954)

6700. [fix\(ci\): skip macOS TS tests for native-only PRs](https://github.com/openclaw/openclaw/pull/31628)

6701. [fix\(hooks\): fire message:received internal hook unconditionally](https://github.com/openclaw/openclaw/pull/31431)

6702. [fix\(plugins\): expose requestHeartbeatNow in runtime system API](https://github.com/openclaw/openclaw/pull/31660)

6703. [fix\(identity\): support fullwidth colon and CJK labels in IDENTITY.md](https://github.com/openclaw/openclaw/pull/31433)

6704. [fix\(agents\): recover reasoning-only vLLM OpenAI-compat replies](https://github.com/openclaw/openclaw/pull/31746)

6705. [fix\(config\): align snapshot normalization chain to prevent config clobber on plugin writes](https://github.com/openclaw/openclaw/pull/31474)

6706. [fix\(android\): attach auth headers for trusted canvas WebView URLs](https://github.com/openclaw/openclaw/pull/31688)

6707. [feat\(agents\): add per-model contextTokens override](https://github.com/openclaw/openclaw/pull/31465)

6708. [fix\(telegram\): truncate long callback data instead of silently dropping buttons](https://github.com/openclaw/openclaw/pull/31948)

6709. [fix\(sandbox\): resolve container cwd for fs bridge relative paths](https://github.com/openclaw/openclaw/pull/31848)

6710. [fix\(agents\): forward disableMessageTool and requireExplicitMessageTarget to runEmbeddedAttempt](https://github.com/openclaw/openclaw/pull/31419)

6711. [fix\(sandbox\): handle directories correctly in boundary checks](https://github.com/openclaw/openclaw/pull/31477)

6712. [fix\(feishu\): upload local images directly when loadWebMedia path check fails](https://github.com/openclaw/openclaw/pull/31402)

6713. [fix\(ui\): unstick cron new-job form panel](https://github.com/openclaw/openclaw/pull/31736)

6714. [fix\(chat\): add null guards to prevent undefined .includes\(\) crashes](https://github.com/openclaw/openclaw/pull/31941)

6715. [fix\(update\): resolve symlinked global bin roots for updates](https://github.com/openclaw/openclaw/pull/31626)

6716. [fix\(ui\): keep cron New Job panel in normal scroll flow](https://github.com/openclaw/openclaw/pull/31641)

6717. [Telegram: use HTML-aware outbound queue chunking](https://github.com/openclaw/openclaw/pull/32071)

6718. [feat\(memory\): change QMD searchMode default from "search" to "query"](https://github.com/openclaw/openclaw/pull/31217)

6719. [fix\(logging\): keep subsystem console timestamps in local timezone](https://github.com/openclaw/openclaw/pull/31612)

6720. [fix\(logging\): use local timezone for subsystem logger timestamps](https://github.com/openclaw/openclaw/pull/31466)

6721. [nostr: fix DM subscription/start lifecycle and outbound adapter parity](https://github.com/openclaw/openclaw/pull/32269)

6722. [fix\(security\): enforce immutable Discord user ID for owner authorization](https://github.com/openclaw/openclaw/pull/31291)

6723. [fix\(signal\): ignore non-deliver group update events](https://github.com/openclaw/openclaw/pull/31738)

6724. [Hooks: persist session-memory on automatic session:end rollovers](https://github.com/openclaw/openclaw/pull/31571)

6725. [fix\(auth\): improve missing API key guidance for model selection](https://github.com/openclaw/openclaw/pull/31755)

6726. [Signal: ignore group settings update events](https://github.com/openclaw/openclaw/pull/31318)

6727. [fix\(auth\): add missing API key setup hints](https://github.com/openclaw/openclaw/pull/31712)

6728. [fix\(plugins\): load plugin registry for agent command so hooks fire](https://github.com/openclaw/openclaw/pull/31405)

6729. [fix\(agents\): add provider-specific missing API key guidance](https://github.com/openclaw/openclaw/pull/31659)

6730. [Gateway: tolerate transient launchctl service-miss on restart](https://github.com/openclaw/openclaw/pull/31549)

6731. [fix\(auth\): add actionable missing provider key guidance](https://github.com/openclaw/openclaw/pull/31620)

6732. [TUI: make missing API key fallback errors actionable](https://github.com/openclaw/openclaw/pull/31585)

6733. [Mattermost: honor chatmode in group mention gating](https://github.com/openclaw/openclaw/pull/32151)

6734. [fix\(agents\): include env var hint in missing API key error message](https://github.com/openclaw/openclaw/pull/31556)

6735. [test\(cron\): isolate model precedence cases for bun stability](https://github.com/openclaw/openclaw/pull/32107)

6736. [Sync upstream updates](https://github.com/openclaw/openclaw/pull/31134)

6737. [\[Core\] Optimize CLI-to-Gateway WebSocket connection handling and reduce latency](https://github.com/openclaw/openclaw/pull/31650)

6738. [Architectural evolution hive forge proactive 8595148831879166633](https://github.com/openclaw/openclaw/pull/26955)

6739. [Rykiri system update](https://github.com/openclaw/openclaw/pull/29805)

6740. [Claude/enable discord channel 0 u dhv](https://github.com/openclaw/openclaw/pull/30347)

6741. [fix\(docs\): improve README sponsors table formatting for better readability](https://github.com/openclaw/openclaw/pull/31666)

6742. [Create operational guidelines for Yota Corp. assistant](https://github.com/openclaw/openclaw/pull/30819)

6743. [The first letter must be capitalized](https://github.com/openclaw/openclaw/pull/31691)

6744. [Update packages](https://github.com/openclaw/openclaw/pull/30042)

6745. [Feat/my changes](https://github.com/openclaw/openclaw/pull/28317)

6746. [fix\(slack\): apply mrkdwn conversion in streaming and preview paths](https://github.com/openclaw/openclaw/pull/31925)

6747. [openclaw](https://github.com/openclaw/openclaw/pull/31726)

6748. [fix\(sandbox\): allow mkdirp safety checks on existing directory targets](https://github.com/openclaw/openclaw/pull/28863)

6749. [fix\(webchat\): allow image-only Control UI sends](https://github.com/openclaw/openclaw/pull/31709)

6750. [Fix formatting of contributor images in README](https://github.com/openclaw/openclaw/pull/31532)

6751. [UI: replace gateway reconnect magic numbers with constants](https://github.com/openclaw/openclaw/pull/31587)

6752. [UI: extract magic numbers in GatewayBrowserClient reconnect logic into named constants \( 30402\)](https://github.com/openclaw/openclaw/pull/30498)

6753. [fix\(feishu\): suppress stale missing-scope grant notices](https://github.com/openclaw/openclaw/pull/31870)

6754. [Discord: keep slash interaction reply when using message.send \( 31246\)](https://github.com/openclaw/openclaw/pull/31525)

6755. [fix\(security\): reject placeholder secrets in config.apply/config.patch writes](https://github.com/openclaw/openclaw/pull/28114)

6756. [fix\(feishu\): persist dedup cache across gateway restarts via warmup](https://github.com/openclaw/openclaw/pull/31605)

6757. [fix\(hooks\): propagate ephemeral sessionId through embedded tool contexts](https://github.com/openclaw/openclaw/pull/32273)

6758. [fix: log errors instead of silently swallowing them in media cleanup](https://github.com/openclaw/openclaw/pull/28801)

6759. [fix\(agents\): load bootstrap files from explicit agentDir with proper safeguards](https://github.com/openclaw/openclaw/pull/29545)

6760. [fix\(gateway\): use VERSION constant for Web UI version display](https://github.com/openclaw/openclaw/pull/31752)

6761. [fix\(ollama\): fall back to reasoning field when content is empty \( 27806\)](https://github.com/openclaw/openclaw/pull/28123)

6762. [fix\(sandbox\): allow mkdirp on existing workspace dirs \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30594)

6763. [fix\(cron\): persist lightContext on cron edit \(fixes 31425\)](https://github.com/openclaw/openclaw/pull/31601)

6764. [fix\(cron\): persist lightContext in mergeCronPayload and buildPayloadFromPatch](https://github.com/openclaw/openclaw/pull/31463)

6765. [fix\(hooks\): emit message:sent hook for normal agent replies on all channels](https://github.com/openclaw/openclaw/pull/31842)

6766. [fix\(hooks\): emit message:sent for dispatcher-based replies](https://github.com/openclaw/openclaw/pull/31735)

6767. [fix\(webchat\): preserve streamed text across tool finalization](https://github.com/openclaw/openclaw/pull/29514)

6768. [feat\(security\): audit workspace skill symlink escapes](https://github.com/openclaw/openclaw/commit/132794fe74d233098e71e4cde19a5d3f25473552)

6769. [fix\(locks\): reclaim stale session locks across reboot](https://github.com/openclaw/openclaw/pull/30525)

6770. [docs\(security\): clarify trusted-local hardening-only cases](https://github.com/openclaw/openclaw/commit/d4ec0ed3c78fd1f5a3bc020fa00c95a2884eae6e)

6771. [fix\(cli\): expose tool deny and sandbox status in agents list](https://github.com/openclaw/openclaw/pull/31631)

6772. [fix\(browser\): use CDP command probe for cdpReady health](https://github.com/openclaw/openclaw/pull/31421)

6773. [fix\(gateway\): check URL path before HTTP method in control UI handler](https://github.com/openclaw/openclaw/pull/29003)

6774. [fix\(security\): fail-close node camera URL downloads](https://github.com/openclaw/openclaw/commit/3bf19d6f40a0aaa55818b96eede3d05130c02533)

6775. [fix\(plugins\): allow bundled manifest hardlinks in pnpm installs](https://github.com/openclaw/openclaw/pull/30229)

6776. [fix\(plugins\): allow hardlinked files for pnpm compatibility](https://github.com/openclaw/openclaw/pull/29865)

6777. [fix\(feishu\): serialize message handling per chat to prevent skipped messages](https://github.com/openclaw/openclaw/pull/31807)

6778. [skills: add sysmon skill for system resource monitoring](https://github.com/openclaw/openclaw/pull/30163)

6779. [feat: Add AGNTCY Agent Identity CLI skill](https://github.com/openclaw/openclaw/pull/31871)

6780. [Telegram: preserve original file name from Bot API when saving inbound documents \( 31768\)](https://github.com/openclaw/openclaw/pull/31798)

6781. [fix\(heartbeat\): skip heartbeat when session was recently active](https://github.com/openclaw/openclaw/pull/28655)

6782. [docs: expand Japanese documentation](https://github.com/openclaw/openclaw/pull/30659)

6783. [fix\(gateway\): strip x-stainless- headers to prevent Cloudflare blocks](https://github.com/openclaw/openclaw/pull/31801)

6784. [docs: Add complete Korean translation for all documentation pages.](https://github.com/openclaw/openclaw/pull/31277)

6785. [fix: recreate fallback temp dir when it exists but is invalid](https://github.com/openclaw/openclaw/pull/27410)

6786. [fix\(browser\): fallback AI snapshot on CDP timeout \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30702)

6787. [fix\(sandbox\): make /workspace bind mount read-only when workspaceAcce…](https://github.com/openclaw/openclaw/pull/32227)

6788. [fix\(plugins\): expose ephemeral sessionId in tool contexts for per-conversation isolation](https://github.com/openclaw/openclaw/pull/31304)

6789. [discord: close native slash interactions on zero-payload dispatch](https://github.com/openclaw/openclaw/pull/32251)

6790. [config: avoid raw redaction collisions on round-trip](https://github.com/openclaw/openclaw/pull/32238)

6791. [fix\(feishu\): strip group:/dm: prefix in normalizeFeishuTarget](https://github.com/openclaw/openclaw/pull/31459)

6792. [fix\(browser\): allow loopback CDP profiles to bypass SSRF navigation guard](https://github.com/openclaw/openclaw/pull/24385)

6793. [telegram: guard malformed plugin command specs in menu sync](https://github.com/openclaw/openclaw/pull/32234)

6794. [Test change to trigger Refacto review](https://github.com/openclaw/openclaw/pull/18971)

6795. [Update print statement from 'Hello' to 'Goodbye'](https://github.com/openclaw/openclaw/pull/17976)

6796. [secrets: default exec no-output timeout to timeoutMs](https://github.com/openclaw/openclaw/pull/32235)

6797. [fixed stacy voice](https://github.com/openclaw/openclaw/pull/17007)

6798. [Claude/review deployment setup wbbcc](https://github.com/openclaw/openclaw/pull/16707)

6799. [feat\(telegram\): add commandConfig for aliases, hidden commands, and pinned ordering](https://github.com/openclaw/openclaw/pull/20863)

6800. [Claude/hive landing page c tqx s](https://github.com/openclaw/openclaw/pull/22612)

6801. [feat: Native MCP \(Model Context Protocol\) client support](https://github.com/openclaw/openclaw/pull/21530)

6802. [Create ContextMemory documentation](https://github.com/openclaw/openclaw/pull/22141)

6803. [status: report latest runtime model when selected model drifts](https://github.com/openclaw/openclaw/pull/32210)

6804. [Security: enforce ACP sandbox inheritance for sessions spawn \( 32254\)](https://github.com/openclaw/openclaw/commit/ac11f0af731d41743ba02d8595f4d0fe747336e3)

6805. [security: add local-model-only security mode for corporate LAN deploy…](https://github.com/openclaw/openclaw/pull/27991)

6806. [reply: suppress uppercase NO REPLY lead fragments](https://github.com/openclaw/openclaw/pull/32172)

6807. [fix\(ui\): avoid toSorted in cron suggestions](https://github.com/openclaw/openclaw/pull/31775)

6808. [fix\(slack\): keep top-level channel turns in one session when replyToMode off](https://github.com/openclaw/openclaw/pull/32193)

6809. [fix\(webchat\): suppress NO REPLY control token in chat UI](https://github.com/openclaw/openclaw/pull/32045)

6810. [Gateway: hide NO REPLY-only entries from chat.history](https://github.com/openclaw/openclaw/pull/32082)

6811. [Nostr Channel: Multiple bugs preventing proper operation](https://github.com/openclaw/openclaw/issues/25240)

6812. [fix\(hooks\): consolidate after tool call context + single-fire behavior](https://github.com/openclaw/openclaw/pull/32201)

6813. [fix\(hooks\): deduplicate after tool call hook in embedded runs \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/27283)

6814. [fix\(hooks\): propagate sessionKey in after tool call context](https://github.com/openclaw/openclaw/pull/30511)

6815. [fix\(hooks\): thread agentId into after tool call hook context](https://github.com/openclaw/openclaw/pull/30527)

6816. [hooks: pass embedded sessionKey to after tool call context](https://github.com/openclaw/openclaw/pull/32142)

6817. [test\(security\): fix flake in skill scanner cache invalidation test](https://github.com/openclaw/openclaw/pull/32159)

6818. [Proposal: Optional OpenMork integration path \(docs + adapter skeleton, opt-in\)](https://github.com/openclaw/openclaw/issues/32248)

6819. [fix\(hooks\): consolidate after tool call context + single-fire behavior \( 32201\)](https://github.com/openclaw/openclaw/commit/44183c6eb19eff324819dba74a5b9eae735c5e2f)

6820. [telegram: isolate DM sessions by sender id when chat.id differs](https://github.com/openclaw/openclaw/pull/32207)

6821. [feat: add Hanzo Search, Crawl, and Vector bot skills](https://github.com/openclaw/openclaw/pull/32213)

6822. [security\(voice-call\): path-based stream token for Twilio WebSocket auth](https://github.com/openclaw/openclaw/pull/21050)

6823. [feat\(security\): Harden Docker browser container chromium flags \( 23889\)](https://github.com/openclaw/openclaw/pull/31504)

6824. [Cron: suppress HEARTBEAT OK fallback summary enqueue](https://github.com/openclaw/openclaw/pull/32078)

6825. [OpenClaw has ReDoS and regex injection via unescaped Feishu mention metadata in RegExp construction](https://github.com/advisories/GHSA-c6hr-w26q-c636)

6826. [fix\(slack\): prevent duplicate DM processing from app mention events](https://github.com/openclaw/openclaw/pull/32190)

6827. [fix\(security\): enforce ACP sandbox inheritance for cross-agent spawns](https://github.com/openclaw/openclaw/pull/32199)

6828. [OpenClaw's sandboxed sessions spawn now enforces sandbox inheritance for cross-agent spawns](https://github.com/advisories/GHSA-p7gr-f84w-hqg5)

6829. [OpenClaw: Browser control startup could continue unauthenticated after auth bootstrap failure](https://github.com/advisories/GHSA-vpj2-69hf-rppw)

6830. [fix\(slack\): detect implicit thread mention when bot participated but did not start thread \[claude, human developer ov...](https://github.com/openclaw/openclaw/pull/30255)

6831. [Feat/native llama cpp inference](https://github.com/openclaw/openclaw/pull/32175)

6832. [fix\(security\): enforce sandbox inheritance for ACP runtime spawn \(GHSA-p7gr-f84w-hqg5\)](https://github.com/openclaw/openclaw/pull/32066)

6833. [fix: pass proxy-aware fetchFn to media understanding providers](https://github.com/openclaw/openclaw/pull/27093)

6834. [infra: escape exec allowlist regex literals for metacharacter paths](https://github.com/openclaw/openclaw/pull/32157)

6835. [gateway: hot-reload channel health monitor interval changes](https://github.com/openclaw/openclaw/pull/32147)

6836. [\[Bug\] Security Scanner: False Positive for 'OpenClaw port exposed on public interface'](https://github.com/openclaw/openclaw/issues/32184)

6837. [\[Bug\]: resolveSandboxDockerConfig\(\) drops dangerouslyAllow fields from sandbox config](https://github.com/openclaw/openclaw/issues/31931)

6838. [Telegram: keep long model callbacks selectable in /models picker](https://github.com/openclaw/openclaw/pull/31857)

6839. [perf\(core\): speed up routing, pairing, slack, and security scans](https://github.com/openclaw/openclaw/commit/5a32a66aa8acedf7da61a0c58b2b28905436d337)

6840. [fix\(msteams\): prevent auth header leakage on redirect fallback](https://github.com/openclaw/openclaw/pull/25045)

6841. [\[AI-assisted\] Telegram: add reaction state machine with fallback and cleanup](https://github.com/openclaw/openclaw/pull/21346)

6842. [Update installation notes with an easy --no-onboard option](https://github.com/openclaw/openclaw/pull/31858)

6843. [fix\(msteams\): use proactive messaging for replies to avoid revoked turn context](https://github.com/openclaw/openclaw/pull/27300)

6844. [fix\(msteams\): keep provider promise pending until abort to stop auto-restart loop](https://github.com/openclaw/openclaw/pull/22605)

6845. [fix\(config\): harden backup file permissions and clean orphan .bak files](https://github.com/openclaw/openclaw/pull/31718)

6846. [security\(msteams\): preserve guard ownership of dispatcher redirects](https://github.com/openclaw/openclaw/pull/25955)

6847. [scripts: add hardened IBM WML OpenAI bridge example](https://github.com/openclaw/openclaw/pull/32146)

6848. [fix\(telegram\): preserve original filename for inbound document/audio/video](https://github.com/openclaw/openclaw/pull/31837)

6849. [fix\(models\): label codex weekly usage windows correctly](https://github.com/openclaw/openclaw/pull/31938)

6850. [fix\(discord\): use per-channel message queues to restore parallel agent dispatch](https://github.com/openclaw/openclaw/pull/31927)

6851. [WhatsApp: guard main DM last-route to single owner](https://github.com/openclaw/openclaw/pull/32099)

6852. [fix\(gateway\): persist streamed text when webchat final event lacks message](https://github.com/openclaw/openclaw/pull/31920)

6853. [fix\(security\): harden msteams webhook ingress timeouts](https://github.com/openclaw/openclaw/pull/25960)

6854. [Gateway: suppress NO REPLY lead-fragment chat leaks](https://github.com/openclaw/openclaw/pull/32116)

6855. [fix\(config\): preserve env var refs during gateway startup config writes](https://github.com/openclaw/openclaw/pull/24379)

6856. [fix\(agents\): truncate subagent completion message exceeding channel limit](https://github.com/openclaw/openclaw/pull/25188)

6857. [perf\(security\): cache scanner directory walks](https://github.com/openclaw/openclaw/commit/2f352306fe083295035d1d92aa7b77c3f46070b1)

6858. [fix\(synology-chat\): prevent restart loop in startAccount](https://github.com/openclaw/openclaw/pull/23074)

6859. [fix\(sessions\): reclaim orphan same-pid legacy lock files](https://github.com/openclaw/openclaw/pull/32081)

6860. [fix\(cron\): migrate legacy string schedule/command cron store jobs](https://github.com/openclaw/openclaw/pull/31926)

6861. [fix\(agents\): map sandbox workdir container paths to host](https://github.com/openclaw/openclaw/pull/31841)

6862. [fix\(security\): decouple external hook trust from session key format](https://github.com/openclaw/openclaw/pull/21588)

6863. [feat\(synology-chat\): add group/channel support](https://github.com/openclaw/openclaw/pull/23464)

6864. [fix\(synology-chat\): fix outbound delivery, health monitor restart loop, and native commands](https://github.com/openclaw/openclaw/pull/24274)

6865. [Media: sanitize Content-Disposition filenames from remote fetches](https://github.com/openclaw/openclaw/pull/27818)

6866. [fix\(synology-chat\): enforce bounded webhook body reads](https://github.com/openclaw/openclaw/pull/25831)

6867. [fix\(plugins\): support legacy install entry fallback](https://github.com/openclaw/openclaw/pull/32055)

6868. [fix\(matrix\): bootstrap missing crypto runtime after script-skipped installs](https://github.com/openclaw/openclaw/pull/31989)

6869. [fix\(synology-chat\): support JSON/alias payloads and ACK webhook with 204](https://github.com/openclaw/openclaw/pull/26635)

6870. [Telegram: skip deleteMyCommands before non-empty command sync](https://github.com/openclaw/openclaw/pull/32092)

6871. [fix\(web\): strip HTML tags before WhatsApp delivery](https://github.com/openclaw/openclaw/pull/31917)

6872. [fix\(whatsapp\): strip HTML tags before delivery to plain-text surface](https://github.com/openclaw/openclaw/pull/31908)

6873. [fix\(plugins\): support legacy install entry fallback \( 32055\)](https://github.com/openclaw/openclaw/commit/fbd1210ec2400d55eed2615e17cc0a1a0d620aff)

6874. [fix\(slack\): apply markdownToSlackMrkdwn conversion in native streaming path](https://github.com/openclaw/openclaw/pull/31977)

6875. [fix\(security\): harden file installs and race-path tests](https://github.com/openclaw/openclaw/commit/dbbd41a2edf80fc995de313428e4ca7add4db044)

6876. [feat\(security\): Harden Docker browser container chromium flags \( 23889\) \( 31504\)](https://github.com/openclaw/openclaw/commit/a19a7f5e6e4f771b2cb0ed1cc98abc81efc1c2b5)

6877. [fix\(reply\): prefer provider over surface for run channel fallback](https://github.com/openclaw/openclaw/pull/31880)

6878. [fix\(heartbeat\): reload config on wake runs](https://github.com/openclaw/openclaw/pull/31722)

6879. [fix\(gateway\): reload heartbeat config when models change](https://github.com/openclaw/openclaw/pull/31747)

6880. [feat\(adapters\): add sendPayload to batch-d \(Zalo, Zalouser, core outbound plugins\)](https://github.com/openclaw/openclaw/pull/30144)

6881. [voice-call: enforce exact webhook path matching for inbound webhooks](https://github.com/openclaw/openclaw/pull/31930)

6882. [Railway fixed](https://github.com/openclaw/openclaw/pull/32074)

6883. [fix\(skills\): convert sherpa-onnx-tts bin script from CommonJS to ESM](https://github.com/openclaw/openclaw/pull/31992)

6884. [fix\(telegram\): reduce startup command sync API pressure](https://github.com/openclaw/openclaw/pull/32049)

6885. [fix\(telegram\): harden plugin native menu command normalization](https://github.com/openclaw/openclaw/pull/31997)

6886. [fix\(browser\): default to openclaw profile when unspecified](https://github.com/openclaw/openclaw/pull/32031)

6887. [feat\(security\): add manifest scanner for SKILL.md trust analysis](https://github.com/openclaw/openclaw/pull/13894)

6888. [fix\(memory-lancedb\): pass dimensions to embedding API call](https://github.com/openclaw/openclaw/pull/32036)

6889. [fix\(browser\): fail closed browser auth bootstrap \(GHSA-vpj2-69hf-rppw\)](https://github.com/openclaw/openclaw/pull/32047)

6890. [\[Feature\]: Allow cron/scheduling tools inside sandbox containers](https://github.com/openclaw/openclaw/issues/29921)

6891. [fix\(deps\): add strip-ansi runtime dependency](https://github.com/openclaw/openclaw/pull/29343)

6892. [fix\(launchd\): set restrictive umask in generated gateway plist](https://github.com/openclaw/openclaw/pull/32022)

6893. [fix\(doctor\): avoid false warning for local memory defaults](https://github.com/openclaw/openclaw/pull/32042)

6894. [fix\(security\): trust localized SYSTEM ACL aliases on Windows](https://github.com/openclaw/openclaw/pull/31817)

6895. [fix\(feishu\): strip group: and channel: prefixes in normalizeFeishuTarget](https://github.com/openclaw/openclaw/pull/31833)

6896. [fix\(slack\): avoid invalid Bolt typed message handlers](https://github.com/openclaw/openclaw/pull/32037)

6897. [fix\(slack\): register message.channels and message.groups handlers](https://github.com/openclaw/openclaw/pull/31725)

6898. [fix\(whatsapp\): restore direct inbound metadata for relay agents](https://github.com/openclaw/openclaw/pull/31969)

6899. [fix\(gateway\): move plugin HTTP routes before Control UI SPA catch-all](https://github.com/openclaw/openclaw/pull/31885)

6900. [fix\(slack\): remove message.channels/message.groups handlers that crash Bolt 4.6](https://github.com/openclaw/openclaw/pull/32033)

6901. [fix\(skills\): run sherpa-onnx-tts bin under ESM](https://github.com/openclaw/openclaw/pull/31965)

6902. [fix\(ui\): keep models.providers editable for SecretInput unions](https://github.com/openclaw/openclaw/pull/31939)

6903. [UI/Config: keep provider maps editable with wildcard unsupported paths](https://github.com/openclaw/openclaw/pull/31576)

6904. [fix\(ui\): support string-object unions in config form schema](https://github.com/openclaw/openclaw/pull/31762)

6905. [fix\(ui\): simplify mixed primitive+complex unions in config form schem…](https://github.com/openclaw/openclaw/pull/31452)

6906. [fix\(auto-reply\): set messageChannel explicitly to prevent webchat fallback](https://github.com/openclaw/openclaw/pull/31887)

6907. [fix\(telegram\): guard malformed plugin command specs in menu sync](https://github.com/openclaw/openclaw/pull/31974)

6908. [fix\(skills\): use ESM imports in sherpa-onnx-tts launcher](https://github.com/openclaw/openclaw/pull/31978)

6909. [fix\(daemon\): harden launchd plist with umask 077](https://github.com/openclaw/openclaw/pull/31919)

6910. [fix\(daemon\): add restrictive Umask to LaunchAgent plist template](https://github.com/openclaw/openclaw/pull/31929)

6911. [fix\(sandbox\): join setupCommand array elements with newline separators](https://github.com/openclaw/openclaw/pull/31940)

6912. [fix\(cli\): apply --profile before dotenv loading in runCli](https://github.com/openclaw/openclaw/pull/31958)

6913. [fix\(agents\): sanitize tool call ids for openai-completions](https://github.com/openclaw/openclaw/pull/31964)

6914. [docs\(security\)!: document messaging-only onboarding default and hook/model risk](https://github.com/openclaw/openclaw/commit/cf5702233c80c4f354b15b178e6b5976a3791acc)

6915. [fix\(cli\): apply --profile before dotenv bootstrap in runCli](https://github.com/openclaw/openclaw/pull/31950)

6916. [fix\(agents\): sanitize openai-completions tool call ids before dispatch](https://github.com/openclaw/openclaw/pull/31947)

6917. [refactor\(security\): split gateway auth suites and share safe write path checks](https://github.com/openclaw/openclaw/commit/83c8406f01af9a8d9a47fd0e51abab5485083f6c)

6918. [test\(perf\): drop duplicate gateway config patch validation case](https://github.com/openclaw/openclaw/commit/fc0d374390569344419ce02616acb55b8d1cc670)

6919. [feat: add Amazon Bedrock as first-class onboarding provider](https://github.com/openclaw/openclaw/pull/19841)

6920. [fix\(security\): harden zip write race handling](https://github.com/openclaw/openclaw/commit/7dac9b05dd9d38dd3929637f26fa356fd8bdd107)

6921. [feat\(agents\): make core system-prompt sections overrideable via workspace markdown files](https://github.com/openclaw/openclaw/pull/25938)

6922. [refactor\(security\): table-drive wrapper approval pinning tests](https://github.com/openclaw/openclaw/commit/aee27d0e3826f19c0e55b5a40a860b3f091d11e1)

6923. [refactor\(security\): unify hardened install and fs write flows](https://github.com/openclaw/openclaw/commit/d4bf07d07576a9750e7968a7e646b612ba4acb85)

6924. [fix\(gateway\): run plugin HTTP routes before Control UI SPA catch-all](https://github.com/openclaw/openclaw/pull/31906)

6925. [fix\(security\): preserve system.run wrapper approval semantics](https://github.com/openclaw/openclaw/commit/dded569626b0d8e7bdab10b5e7528b6caf73a0f1)

6926. [feat: add CRP, M365, Outlook skills + gitignore work-specific skills](https://github.com/openclaw/openclaw/pull/31759)

6927. [fix\(security\): unify root-bound write hardening](https://github.com/openclaw/openclaw/commit/104d32bb64cdf19d5e77f70553a511a2ae90ad1c)

6928. [docs\(windows\): add pre-login WSL2 gateway auto-start flow](https://github.com/openclaw/openclaw/pull/31648)

6929. [fix\(security\): harden workspace bootstrap boundary reads](https://github.com/openclaw/openclaw/commit/07b16d5ad0fd7fbd3ac430a77cf1df846a39938f)

6930. [docs\(windows\): document WSL2 gateway auto-start before login](https://github.com/openclaw/openclaw/pull/31616)

6931. [fix\(ui\): prevent config page save button from being clipped by overflow](https://github.com/openclaw/openclaw/pull/31737)

6932. [fix\(slack\): apply markdownToSlackMrkdwn in native streaming path](https://github.com/openclaw/openclaw/pull/31916)

6933. [refactor\(security\): split sandbox media staging and stream safe copies](https://github.com/openclaw/openclaw/commit/4a80311628fb6020deced138c6f9774dd8e1aaf1)

6934. [ci\(windows\): skip A2UI bundling in sharded test lanes](https://github.com/openclaw/openclaw/pull/28049)

6935. [test\(ci\): make tests cross-platform \(Windows\) + add basic sanitization util](https://github.com/openclaw/openclaw/pull/7507)

6936. [making pnpm build:ui and pnpm build to work on windows](https://github.com/openclaw/openclaw/pull/18493)

6937. [fix\(tests\): Windows platform test compatibility](https://github.com/openclaw/openclaw/pull/26554)

6938. [test\(exec\): fix Windows-flaky sandbox implicit default test](https://github.com/openclaw/openclaw/pull/24070)

6939. [test\(fs-safe\): make HOME tilde assertion windows-safe](https://github.com/openclaw/openclaw/pull/30906)

6940. [test\(feishu\): stabilize proxy env precedence test on windows](https://github.com/openclaw/openclaw/pull/29696)

6941. [test\(bash-tools\): fix Windows CI path prepend assertion](https://github.com/openclaw/openclaw/pull/26049)

6942. [fix\(test\): fix flaky Windows CI failure in subagent-announce.format.test](https://github.com/openclaw/openclaw/pull/31299)

6943. [refactor: consolidate DM policy config-path resolution into shared SDK helper](https://github.com/openclaw/openclaw/pull/31874)

6944. [refactor\(security\): split safe-regex parse and bounded matching](https://github.com/openclaw/openclaw/commit/031bf0c6c026ec7be86ff3d52c6b826b5f116f9c)

6945. [fix\(telegram\): preserve original filename for inbound documents](https://github.com/openclaw/openclaw/pull/31788)

6946. [fix\(slack\): use users.info for ID-based allowlist to avoid rate-limit loop](https://github.com/openclaw/openclaw/pull/31794)

6947. [fix\(test\): use NTFS junctions and platform guards for symlink tests on Windows \(openclaw 28747\) thanks @arosstale](https://github.com/openclaw/openclaw/commit/1b462ed174e662374ad6ced13f57a03caf4c8b28)

6948. [perf\(security\): bound regex input in filters and redaction](https://github.com/openclaw/openclaw/commit/b1592457fa1e197afaac8358b834e8e6d861b6ae)

6949. [fix\(security\): block quantified ambiguous alternation regex](https://github.com/openclaw/openclaw/commit/31c7637e0fd653a83d331fcaa41e27c2b2ce58ca)

6950. [fix\(security\): harden tar archive extraction parity](https://github.com/openclaw/openclaw/commit/0dbb92dd2bcf9a32379d11c0f11ed016669dae3e)

6951. [fix\(security\): harden sandbox media staging destination writes](https://github.com/openclaw/openclaw/commit/17ede52a4be3034f6ec4b883ac6b81ad0101558a)

6952. [fix\(gateway\): let POST requests pass through root-mounted Control UI to plugin handlers](https://github.com/openclaw/openclaw/pull/31349)

6953. [fix: bypass root Control UI for exact webhook routes](https://github.com/openclaw/openclaw/pull/31434)

6954. [fix: preserve core route precedence for plugin webhooks](https://github.com/openclaw/openclaw/pull/31423)

6955. [fix\(gateway\): route plugin webhook POSTs before control UI to prevent 405](https://github.com/openclaw/openclaw/pull/31742)

6956. [fix\(exec\): resolve PATH key case-insensitively for Windows pathPrepend](https://github.com/openclaw/openclaw/pull/31879)

6957. [Fix/heading levels and links](https://github.com/openclaw/openclaw/pull/31881)

6958. [fix\(tsgo\): unblock baseline type errors](https://github.com/openclaw/openclaw/pull/31873)

6959. [Feature: bwrap as sandbox backend](https://github.com/openclaw/openclaw/pull/28599)

6960. [feat\(cron\): add failure destination support to failed cron jobs](https://github.com/openclaw/openclaw/pull/31059)

6961. [macOS/Config: assimilate Aperture model routing + harden chat run reconciliation](https://github.com/openclaw/openclaw/pull/24747)

6962. [Browser: bypass proxy for loopback CDP health probes](https://github.com/openclaw/openclaw/pull/31553)

6963. [fix\(security\): harden sms.send dangerous-node defaults](https://github.com/openclaw/openclaw/commit/3e5762c288813724ddbc3e2e2d2e599fc5950486)

6964. [Slack: agent workspace- media paths blocked after 2026.2.26 security hardening \(regression\)](https://github.com/openclaw/openclaw/issues/30871)

6965. [Feishu: parse group/dm target prefixes as intended receive IDs](https://github.com/openclaw/openclaw/pull/31594)

6966. [security\(zalo\): scope pairing approvals to accountId](https://github.com/openclaw/openclaw/pull/26121)

6967. [security\(zalouser\): scope pairing-store auth to accountId](https://github.com/openclaw/openclaw/pull/26672)

6968. [fix\(gateway\): allow Google Fonts in Control UI CSP header](https://github.com/openclaw/openclaw/pull/23181)

6969. [fix\(gateway\): allow required Google Fonts origins in Control UI CSP](https://github.com/openclaw/openclaw/pull/29279)

6970. [fix\(ui\): allow Google Fonts in Control UI Content-Security-Policy](https://github.com/openclaw/openclaw/pull/26000)

6971. [fix\(control-ui\): allow Google Fonts in CSP](https://github.com/openclaw/openclaw/pull/26025)

6972. [fix\(csp\): allow Google Fonts in Control UI CSP header](https://github.com/openclaw/openclaw/pull/28202)

6973. [fix\(gateway\): allow Google Fonts origins in Control UI CSP](https://github.com/openclaw/openclaw/pull/26150)

6974. [fix: allow Google Fonts in Control UI CSP header](https://github.com/openclaw/openclaw/pull/26179)

6975. [feat\(cron\): add failure destination support to failed cron jobs \( 31059\)](https://github.com/openclaw/openclaw/commit/4b4ea5df8bc1c5bef4442986b6d168478c00e72d)

6976. [Fix Control UI crash on browsers without Array.prototype.toSorted](https://github.com/openclaw/openclaw/pull/30451)

6977. [fix\(ui\): add Array.prototype.toSorted polyfill for older browsers](https://github.com/openclaw/openclaw/pull/30933)

6978. [fix\(ui\): fallback cron sorting when Array.toSorted is unavailable \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30715)

6979. [UI: restore control page compatibility without toSorted](https://github.com/openclaw/openclaw/pull/31588)

6980. [fix\(control-ui\): make cron suggestion sorting compatible without toSorted \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30823)

6981. [BlueBubbles: text and balloon webhook events use different debounce keys, causing duplicate replies](https://github.com/openclaw/openclaw/issues/31823)

6982. [providers: strip x-stainless- headers for custom upstream providers to avoid Cloudflare blocks \( 31720\)](https://github.com/openclaw/openclaw/pull/31779)

6983. [fix\(security\): recognize localized Windows SYSTEM account in ACL audit](https://github.com/openclaw/openclaw/pull/29698)

6984. [Gateway: shrink config.patch/config.apply responses \(AI-assisted\)](https://github.com/openclaw/openclaw/pull/31777)

6985. [fix\(windows\): implement reliable gateway restart via schtasks helper](https://github.com/openclaw/openclaw/pull/5077)

6986. [feat: Add Windows SCM Service support and Android Termux guide](https://github.com/openclaw/openclaw/pull/30240)

6987. [fix\(security\): recognize localized Windows SYSTEM account in ACL audit \( 29698\)](https://github.com/openclaw/openclaw/commit/944abe0a6c1eee77667a41c39bfa7febd9ebc489)

6988. [test\(windows\): fix exec wrapper tsgo gate regression](https://github.com/openclaw/openclaw/pull/31771)

6989. [fix\(discord/telegram/slack\): prevent perpetual "typing" status on chat bots](https://github.com/openclaw/openclaw/pull/30857)

6990. [fix\(CI/CD\): use path.resolve in expandHomePrefix test for Windows compat](https://github.com/openclaw/openclaw/pull/30961)

6991. [fix\(slack\): type message.channels/group handlers](https://github.com/openclaw/openclaw/pull/31758)

6992. [Feat add Claude Code SDK provider and onboarding auth choice](https://github.com/openclaw/openclaw/pull/31743)

6993. [fix : normalize local file paths for Windows compatibility across multiple modules](https://github.com/openclaw/openclaw/pull/23729)

6994. [Fix/windows fstat dev mismatch](https://github.com/openclaw/openclaw/pull/22074)

6995. [Handle dev 0 on Windows in sameFileIdentity](https://github.com/openclaw/openclaw/pull/24278)

6996. [fix: pathPrepend case-insensitive PATH key lookup for Windows \( 25399\)](https://github.com/openclaw/openclaw/pull/25421)

6997. [Windows PowerShell reliability fixes \(exec shim + Discord numeric parse + sanitized tool errors\)](https://github.com/openclaw/openclaw/pull/21215)

6998. [fix\(memory\): use shell mode for qmd.cmd spawns on Windows](https://github.com/openclaw/openclaw/pull/25935)

6999. [fix: use shell on Windows for Docker spawn](https://github.com/openclaw/openclaw/pull/24317)

7000. [fix: use shell mode for Signal CLI daemon spawn on Windows](https://github.com/openclaw/openclaw/pull/24315)

去重说明：本页按「标题 + URL」去重后展示。
