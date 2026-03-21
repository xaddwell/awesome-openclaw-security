# GitHub Security Event Records（GitHub 安全事件记录）

7001. [fix: use shell mode for ACP server spawn on Windows](https://github.com/openclaw/openclaw/pull/24314)

7002. [fix\(windows\): spawn .cmd files with shell:true to prevent EINVAL](https://github.com/openclaw/openclaw/pull/25077)

7003. [fix\(process\): resolve EINVAL on Windows](https://github.com/openclaw/openclaw/pull/25040)

7004. [fix\(ui\): the header has been hidden by content in the config page](https://github.com/openclaw/openclaw/pull/31693)

7005. [fix\(cron\): treat gateway timeout as delivered in announce flow to prevent duplicates](https://github.com/openclaw/openclaw/pull/24198)

7006. [fix\(cron\): mark delivered announce retries as successful runs](https://github.com/openclaw/openclaw/pull/30636)

7007. [Web UI Shows Old Version After Update \(2026.2.24 → 2026.2.25\)](https://github.com/openclaw/openclaw/issues/27502)

7008. [fix\(config\): add missing extraArgs to browser zod schema](https://github.com/openclaw/openclaw/pull/29882)

7009. [feat\(security\): Zero-trust secure gateway with secrets proxy](https://github.com/openclaw/openclaw/pull/9271)

7010. [fix\(cron\): recompute nextRunAtMs when schedule timezone is changed](https://github.com/openclaw/openclaw/pull/29016)

7011. [fix\(feishu\): tolerate missing webhook defaults in older plugin-sdk](https://github.com/openclaw/openclaw/pull/31639)

7012. [fix\(agents\): add per-install prompt cache partition key to prevent cross-install cache-slot contention](https://github.com/openclaw/openclaw/pull/25977)

7013. [fix\(security\): add missing Unicode angle bracket homoglyphs](https://github.com/openclaw/openclaw/pull/31030)

7014. [fix\(feishu\): prevent duplicate delivery when message tool uses generic provider](https://github.com/openclaw/openclaw/pull/31538)

7015. [fix\(slack\): add actionable no-mention hint for channel skips](https://github.com/openclaw/openclaw/pull/31702)

7016. [Slack: add message.channels and message.groups handlers for channel visibility\( 31674\)](https://github.com/openclaw/openclaw/pull/31700)

7017. [fix\(slack\): handle channel-scoped message events \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/31681)

7018. [feat\(telegram\): native sendMessageDraft streaming \(Bot API 9.5\)](https://github.com/openclaw/openclaw/pull/31630)

7019. [ui\(cron\): add advanced controls for run-if-due and routing](https://github.com/openclaw/openclaw/pull/31244)

7020. [feat\(hooks\): add auth attribution metadata to agent end llmCalls](https://github.com/openclaw/openclaw/pull/31687)

7021. [feat\(inbound-meta\): add account id to trusted metadata](https://github.com/openclaw/openclaw/pull/26523)

7022. [fix\(sessions\): surface fire-and-forget delivery failures to requester](https://github.com/openclaw/openclaw/pull/31654)

7023. [feat: Auto-label group/channel sessions for dashboard readability](https://github.com/openclaw/openclaw/issues/31661)

7024. [Dependabot: vulnerable transitive dependencies \(tar, fast-xml-parser\)](https://github.com/openclaw/openclaw/issues/31655)

7025. [Discord EventQueue still times out after network improved \(MESSAGE CREATE 30s timeout + Unknown interaction\)](https://github.com/openclaw/openclaw/issues/31649)

7026. [fix\(sandbox\): remap Docker bind sources via gateway mounts \( 31331\)](https://github.com/openclaw/openclaw/pull/31457)

7027. [msteams provider starts twice on gateway boot, causing EADDRINUSE restart loop](https://github.com/openclaw/openclaw/issues/22169)

7028. [Harden control UI asset handling and introduce core architecture](https://github.com/openclaw/openclaw/pull/31635)

7029. [fix\(config\): guard config.apply against catastrophic key loss](https://github.com/openclaw/openclaw/pull/19670)

7030. [fix\(daemon\): gateway stop sends SIGTERM without unloading LaunchAgent on macOS](https://github.com/openclaw/openclaw/pull/25284)

7031. [feat\(providers\): add Qiniu Cloud AI as a built-in provider](https://github.com/openclaw/openclaw/pull/31632)

7032. [test\(perf\): reduce security audit and guardrail overhead](https://github.com/openclaw/openclaw/commit/735216f7e4ce3ffd7976cc6645b241bf28657050)

7033. [feat\(whatsapp\): add linkPreviewPolicy for URL exfiltration protection](https://github.com/openclaw/openclaw/pull/20626)

7034. [fix: reject leaked exec control metadata](https://github.com/openclaw/openclaw/pull/31528)

7035. [\[Feature\]: Provider-agnostic batch tool to reduce tool call context overhead](https://github.com/openclaw/openclaw/issues/31603)

7036. [security: scan SKILL.md and HEARTBEAT.md for injection patterns \( 17 + 21\)](https://github.com/openclaw/openclaw/pull/31592)

7037. [test\(perf\): dedupe setup in cli/security script suites](https://github.com/openclaw/openclaw/commit/96ef6ea3cfd1ffde1aab7d52a37a211cb6846136)

7038. [config: skip empty string in raw redaction to avoid corrupting snapshot](https://github.com/openclaw/openclaw/pull/28214)

7039. [feat: vivgrid provider](https://github.com/openclaw/openclaw/pull/29370)

7040. [fix: add stream idle timeout for hung proxy connections](https://github.com/openclaw/openclaw/pull/31558)

7041. [Fix/browser cdp proxy bypass](https://github.com/openclaw/openclaw/pull/31204)

7042. [Diffs: extend image quality configs and add PDF as a format option](https://github.com/openclaw/openclaw/pull/31342)

7043. [feat\(agents\): add support for Cursor CLI backend](https://github.com/openclaw/openclaw/pull/31536)

7044. [feat: Added proxy support for Docker build and runtime, and updated configuration examples.](https://github.com/openclaw/openclaw/pull/31534)

7045. [Cron: fix New Job section sticky overlap in Control UI \( 31412\)](https://github.com/openclaw/openclaw/pull/31446)

7046. [fix\(discord\): coerce exec approval approver IDs to string to prevent 64-bit truncation \( 22437\)](https://github.com/openclaw/openclaw/pull/22557)

7047. [refactor\(gateway\): eliminate validation/error-handling duplication in server-methods](https://github.com/openclaw/openclaw/pull/31455)

7048. [openclaw agents list should expose tool deny / sandbox status](https://github.com/openclaw/openclaw/issues/31510)

7049. [test+docs: comprehensive coverage and generic framing](https://github.com/openclaw/openclaw/commit/f9c220e2613134c3fad6907dc11746cc6a791ef6)

7050. [fix: drop orphan OpenAI tool results during session sanitization](https://github.com/openclaw/openclaw/pull/28658)

7051. [control-ui: agent runner queue view](https://github.com/openclaw/openclaw/pull/22627)

7052. [build\(deps\): bump github.com/apple/swift-testing from 0.99.0 to 6.2.4 in /Swabble](https://github.com/openclaw/openclaw/pull/31488)

7053. [fix: filter heartbeat tokens in outbound delivery](https://github.com/openclaw/openclaw/pull/31485)

7054. [fix\(browser\): honor profile attachOnly for loopback CDP](https://github.com/openclaw/openclaw/pull/31429)

7055. [\[AI-assisted\] test: fix typing and test fixture issues](https://github.com/openclaw/openclaw/pull/31444)

7056. [fix: heartbeat bug](https://github.com/openclaw/openclaw/pull/29266)

7057. [AI-assisted: fix test typing regressions in routing/session and mock harnesses](https://github.com/openclaw/openclaw/pull/31451)

7058. [fix\(deps\): restore node-domexception for google auth \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30026)

7059. [fix\(gateway\): plaintext ws:// blocked for Docker bind lan \(SECURITY ERROR on private network\)](https://github.com/openclaw/openclaw/pull/21436)

7060. [\[Bug\]: Bug: gateway-client "pairing required" loop on scope upgrade request \(operator.write vs operator.admin\)](https://github.com/openclaw/openclaw/issues/22574)

7061. [fix\(session\): preserve session status model overrides after same-session turns](https://github.com/openclaw/openclaw/pull/31428)

7062. [fix\(browser\): evict stale extension relay targets from cache](https://github.com/openclaw/openclaw/pull/31362)

7063. [fix\(browser\): accept legacy flattened act params](https://github.com/openclaw/openclaw/pull/31359)

7064. [Feature: agents.defaults.subagents.allowAgents for inherited sub-agent access](https://github.com/openclaw/openclaw/issues/31416)

7065. [Docs: expand sandbox guide for common image and Docker bootstrap](https://github.com/openclaw/openclaw/pull/31409)

7066. [docs: add compaction doc link to OpenAI site](https://github.com/openclaw/openclaw/pull/31407)

7067. [fix\(cli\): let browser start honor --timeout](https://github.com/openclaw/openclaw/pull/31365)

7068. [Usage: fix Minimax usage bar showing inverted percent \( 29561\)](https://github.com/openclaw/openclaw/pull/29641)

7069. [docs: add guide for running OpenClaw in macOS Docker container \(Linux/Windows\)](https://github.com/openclaw/openclaw/pull/29767)

7070. [feat\(docker\): add opt-in sandbox support for Docker deployments](https://github.com/openclaw/openclaw/pull/29974)

7071. [feat: Sysbox Docker Runtime for Secure Container Isolation \(Host Maintenance Required\)](https://github.com/openclaw/openclaw/issues/7575)

7072. [fix: notify parent session when subagent results are permanently lost](https://github.com/openclaw/openclaw/pull/29846)

7073. [fix: suppress NO REPLY in sub-agent announce flow](https://github.com/openclaw/openclaw/pull/27586)

7074. [fix\(subagents\): strip trailing NO REPLY from announce output \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30698)

7075. [fix\(subagents\): sanitize completion direct delivery output](https://github.com/openclaw/openclaw/pull/30993)

7076. [fix\(gateway\): fail fast on port-in-use to prevent systemd crash loop](https://github.com/openclaw/openclaw/pull/28247)

7077. [fix\(browser\): preserve debugger attachment across relay disconnects during navigation reattach](https://github.com/openclaw/openclaw/pull/28725)

7078. [feat: add PDF analysis tool with native provider support \( 31319\)](https://github.com/openclaw/openclaw/commit/d0ac1b019517e190e3f6db633ec599636edd8981)

7079. [Docs: add changelog entry for auth permission error](https://github.com/openclaw/openclaw/pull/31367)

7080. [fix\(doctor\): detect groupPolicy allowlist with empty groupAllowFrom](https://github.com/openclaw/openclaw/pull/28477)

7081. [fix\(gateway\): honor browser profile from request body for node proxy calls](https://github.com/openclaw/openclaw/pull/28852)

7082. [fix\(browser\): tolerate brief extension relay disconnects on attached tabs](https://github.com/openclaw/openclaw/pull/30232)

7083. [fix\(auth\): classify permission error as auth permanent for profile fallback](https://github.com/openclaw/openclaw/pull/31324)

7084. [fix\(cli\): prompt for custom provider context window and max tokens](https://github.com/openclaw/openclaw/pull/29760)

7085. [security: scan markdown files for prompt injection patterns](https://github.com/openclaw/openclaw/pull/30178)

7086. [security: flag \[System Message\] prefix as suspicious pattern](https://github.com/openclaw/openclaw/pull/30159)

7087. [fix\(security\): sanitize \[System Message\] injection in inbound channel messages](https://github.com/openclaw/openclaw/pull/30195)

7088. [fix\(browser\): avoid extension profile startup deadlock in browser start](https://github.com/openclaw/openclaw/pull/28855)

7089. [fix\(security\): harden spoofed system marker handling](https://github.com/openclaw/openclaw/commit/5b8f492a48fe2e1f467f78bfa06647cfc7c6f660)

7090. [fix\(sessions\): harden recycled PID lock recovery follow-up](https://github.com/openclaw/openclaw/pull/31320)

7091. [fix\(browser\): retry relay navigation after frame detach](https://github.com/openclaw/openclaw/pull/30612)

7092. [CLI: add config path subcommand to print active config file path](https://github.com/openclaw/openclaw/pull/22462)

7093. [feat: Claude CLI personal-use auth \(no API key required\) + native Anthropic SDK streaming](https://github.com/openclaw/openclaw/pull/23700)

7094. [fix:TypeScript mock signatures in nodes tool + cron CLI tests](https://github.com/openclaw/openclaw/pull/31343)

7095. [fix\(discord\): migrate legacy guild channel keys and stabilize HOME-tilde test \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30653)

7096. [OpenAI-compat: allow disabling stream options for strict providers](https://github.com/openclaw/openclaw/pull/31336)

7097. [fix: handle missing systemctl in containers \( 26089\)](https://github.com/openclaw/openclaw/pull/26699)

7098. [fix\(gateway\): skip device pairing for local backend self-connections](https://github.com/openclaw/openclaw/pull/30801)

7099. [feat\(config\): add openclaw config validate and improve startup error messages](https://github.com/openclaw/openclaw/pull/31220)

7100. [sessions spawn: inline attachments + redaction + hardening](https://github.com/openclaw/openclaw/pull/16761)

7101. [fix\(subagents\): forward parent images through sessions spawn](https://github.com/openclaw/openclaw/pull/28921)

7102. [fix\(telegram\): honor env proxy settings](https://github.com/openclaw/openclaw/pull/29197)

7103. [fix\(voice-call\): play Twilio inbound greeting](https://github.com/openclaw/openclaw/pull/29191)

7104. [fix\(telegram\): keep default account in polling list](https://github.com/openclaw/openclaw/pull/29189)

7105. [fix\(secrets\): default exec no-output timeout to timeoutMs](https://github.com/openclaw/openclaw/pull/28210)

7106. [security\(config\): fail closed on invalid config](https://github.com/openclaw/openclaw/pull/28205)

7107. [fix docker: chown config dir when host uid ! 1000](https://github.com/openclaw/openclaw/pull/31203)

7108. [\(K8S\) add simple K8S quick start tutorial](https://github.com/openclaw/openclaw/pull/26430)

7109. [fix\(webchat\): prevent long responses from disappearing after stream c…](https://github.com/openclaw/openclaw/pull/29703)

7110. [fix\(gateway\): allow ws:// to private network addresses](https://github.com/openclaw/openclaw/pull/28670)

7111. [Feature request: Allow before agent start hooks to cancel/block session execution](https://github.com/openclaw/openclaw/issues/19420)

7112. [Plugin load failure silently allows all tool calls](https://github.com/openclaw/openclaw/issues/20914)

7113. [feat: add read-only channel relay routing config](https://github.com/openclaw/openclaw/pull/29553)

7114. [test: add coverage for sessions spawn model + agentId \( 6817\)](https://github.com/openclaw/openclaw/pull/6875)

7115. [fix\(diffs\): harden viewer security and docs](https://github.com/openclaw/openclaw/commit/4a1be9825421d066a8e768d627ef4dfb75e6b37d)

7116. [fix\(auth\): keep SecretRef-only profiles eligible in auth order](https://github.com/openclaw/openclaw/pull/31288)

7117. [fix\(ui\): add toSorted compatibility for Control UI bootstrap](https://github.com/openclaw/openclaw/pull/31286)

7118. [fix\(tui\): preserve long credential-like tokens in rendered output](https://github.com/openclaw/openclaw/pull/31283)

7119. [fix\(gateway\): make OpenResponses runs abortable via chat.abort](https://github.com/openclaw/openclaw/pull/31282)

7120. [fix\(gateway\): honor x-openclaw-message-channel in /v1/chat/completions](https://github.com/openclaw/openclaw/pull/31279)

7121. [fix\(gateway\): allow ws:// to private network addresses \( 28670\)](https://github.com/openclaw/openclaw/commit/449511484da387d7a281fc9b6fbcc8a450b86f99)

7122. [openclaw 2026.3.1](https://github.com/openclaw/openclaw/releases/tag/v2026.3.1)

7123. [Gateway: add healthz/readyz probe endpoints for container checks](https://github.com/openclaw/openclaw/pull/31272)

7124. [fix\(ui\): stabilize chat item keys to prevent disappearing long messages](https://github.com/openclaw/openclaw/pull/31245)

7125. [Exec/ACP: inject OPENCLAW SHELL into child shell env](https://github.com/openclaw/openclaw/pull/31271)

7126. [\(fix\) Enforce owner-only command authorization for control surfaces](https://github.com/openclaw/openclaw/pull/31248)

7127. [fix\(security\): harden webhook path + browser service auth fail-close](https://github.com/openclaw/openclaw/pull/31171)

7128. [fix\(cron\): guard against year-rollback in croner nextRun](https://github.com/openclaw/openclaw/pull/30777)

7129. [Docs/add korean translation and done 'pnpm check'](https://github.com/openclaw/openclaw/pull/31215)

7130. [feat\(feishu\): add urgent \(buzz\) message tool](https://github.com/openclaw/openclaw/pull/31268)

7131. [Feat/add cron execution hook clean](https://github.com/openclaw/openclaw/pull/29682)

7132. [Extend probe cache TTL to 60 minutes](https://github.com/openclaw/openclaw/pull/30352)

7133. [feat\(web-search\): add Metaso and Qwen as web search providers](https://github.com/openclaw/openclaw/pull/31210)

7134. [Feishu: serialize startup bot-info probes](https://github.com/openclaw/openclaw/pull/29941)

7135. [fix\(slack\): session-based sticky routing + context bloat fixes](https://github.com/openclaw/openclaw/pull/29067)

7136. [fix\(mattermost\): pass localRoots to loadWebMedia for agent workspace paths \(fixes 30830\)](https://github.com/openclaw/openclaw/pull/30839)

7137. [fix\(config\): normalize gateway bind host aliases during migration](https://github.com/openclaw/openclaw/pull/30855)

7138. [feat\(agents\): support thinkingDefault: "adaptive" for Anthropic models](https://github.com/openclaw/openclaw/pull/31227)

7139. [feat/openclaw vm setup gb2 lj](https://github.com/openclaw/openclaw/pull/31235)

7140. [fix\(agents\): unblock gpt-5.3-codex API-key routing and replay](https://github.com/openclaw/openclaw/pull/31083)

7141. [fix\(feishu\): suppress post-tool confirmation text in streaming cards](https://github.com/openclaw/openclaw/pull/29489)

7142. [feat\(feishu\): embed media in streaming cards instead of sending separately](https://github.com/openclaw/openclaw/pull/29486)

7143. [feat\(feishu\): add stream appender registry for active streaming sessions](https://github.com/openclaw/openclaw/pull/29481)

7144. [fix\(tts\): use opus format for Feishu voice messages](https://github.com/openclaw/openclaw/pull/31195)

7145. [\[FEATURE\] Telegram dm topics improved support](https://github.com/openclaw/openclaw/pull/30579)

7146. [fix\(feishu\): prevent duplicate dispatch for concurrent same message id events](https://github.com/openclaw/openclaw/pull/29463)

7147. [Feishu: honor outbound renderMode for outbound messages](https://github.com/openclaw/openclaw/pull/29958)

7148. [Feishu: fallback to create send when reply target is withdrawn](https://github.com/openclaw/openclaw/pull/30444)

7149. [Feishu tools: prefer configured defaultAccount for tool execution](https://github.com/openclaw/openclaw/pull/30438)

7150. [Feishu: normalize provider-prefixed targets](https://github.com/openclaw/openclaw/pull/30428)

7151. [fix\(telegram\): only apply reply-to on first chunk in replyToMode first](https://github.com/openclaw/openclaw/pull/31198)

7152. [fix\(telegram\): only apply reply-to on first chunk when replyToMode is first](https://github.com/openclaw/openclaw/pull/31123)

7153. [fix\(voice-call\): accept externally-initiated outbound Twilio calls](https://github.com/openclaw/openclaw/pull/30904)

7154. [fix\(signal\): filter syncMessage by property existence, not truthiness](https://github.com/openclaw/openclaw/pull/31138)

7155. [Feishu: include quoted/parent message content when forwarding to agen…](https://github.com/openclaw/openclaw/pull/29501)

7156. [Feishu: honor configured default account for outbound resolution](https://github.com/openclaw/openclaw/pull/30432)

7157. [fix\(discord\): add full proxy support for Discord REST API](https://github.com/openclaw/openclaw/pull/28609)

7158. [feat\(gateway\): support multimodal input from gateway clients](https://github.com/openclaw/openclaw/pull/27063)

7159. [fix\(discord\): prevent wildcard component registration collisions](https://github.com/openclaw/openclaw/pull/29459)

7160. [Security: Possible phishing/typosquatting domain \(og-openclaw.com\)](https://github.com/openclaw/openclaw/issues/31214)

7161. [telegram: retry media fetch with IPv4 fallback on connect errors](https://github.com/openclaw/openclaw/pull/30554)

7162. [fix: /model directive splits on first non-path @ for profile IDs](https://github.com/openclaw/openclaw/pull/31197)

7163. [fix\(discord\): keep attachment metadata when media fetch is blocked](https://github.com/openclaw/openclaw/pull/28906)

7164. [fix\(agents\): parse first @ after last slash in splitTrailingAuthProfile](https://github.com/openclaw/openclaw/pull/30932)

7165. [fix\(telegram\): safe DM threadless retry for missing message thread id](https://github.com/openclaw/openclaw/pull/30892)

7166. [security\(feishu\): bind doc create grants to trusted requester context](https://github.com/openclaw/openclaw/pull/31184)

7167. [fix\(telegram\): scope DM topic thread keys by chat id](https://github.com/openclaw/openclaw/pull/31064)

7168. [fix\(slack\): bind download-file to channel/thread scope](https://github.com/openclaw/openclaw/pull/31182)

7169. [security\(feishu\): bind doc create grants to trusted requester context \( 31184\)](https://github.com/openclaw/openclaw/commit/bbab94c1fead9a6fb3db44e605140b2edfa15620)

7170. [docs: add missing security fix to CHANGELOG and browser relay security guide](https://github.com/openclaw/openclaw/pull/31193)

7171. [browser: ensure loopback in no proxy for CDP behind corporate proxy](https://github.com/openclaw/openclaw/pull/29557)

7172. [fix: apply 19779 Docker/TS strict-build fixes](https://github.com/openclaw/openclaw/pull/19807)

7173. [fix\(plugin\): fail-to-install-plugin-in-windows](https://github.com/openclaw/openclaw/pull/31150)

7174. [fix\(ui\): prevent cron edit form from being truncated below viewport](https://github.com/openclaw/openclaw/pull/31133)

7175. [Security: stop writing plaintext openclaw.json.bak on config save](https://github.com/openclaw/openclaw/pull/29823)

7176. [fix\(control-ui\): restore full-width layout for Debug Event Log payloads](https://github.com/openclaw/openclaw/pull/30978)

7177. [Update docker docs with pre-built image instructions](https://github.com/openclaw/openclaw/pull/27214)

7178. [fix\(cron\): send explicit delivery:{mode:"none"} when user selects None in editor](https://github.com/openclaw/openclaw/pull/31145)

7179. [Fix/windows install plugin 2](https://github.com/openclaw/openclaw/pull/31147)

7180. [docs\(changelog\): note security audit and slack download scope hardening](https://github.com/openclaw/openclaw/commit/00d2df46c73611f3c37648381e5a4750b6645b28)

7181. [fix\(security\): warn on wildcard control-ui origins and feishu owner grants](https://github.com/openclaw/openclaw/commit/17bae93680f07496913eb5cae0d3d74fde61b15d)

7182. [fix\(discord\): raise event queue listener timeout for long handlers](https://github.com/openclaw/openclaw/pull/30886)

7183. [fix: drain Telegram polling session after runner stop to prevent 409 conflicts \( 31107\)](https://github.com/openclaw/openclaw/pull/31163)

7184. [fix\(telegram\): handle sendVoice caption-too-long by resending without caption](https://github.com/openclaw/openclaw/pull/31131)

7185. [Telegram: stop bot on polling teardown](https://github.com/openclaw/openclaw/pull/31141)

7186. [fix\(discord\): add debug logs for allowlist drops \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30705)

7187. [UI: cron workspace left/right independent scroll](https://github.com/openclaw/openclaw/pull/29247)

7188. [fix\(cron\): add staleness check for runningAtMs on manual trigger](https://github.com/openclaw/openclaw/pull/17895)

7189. [fix\(cron\): always recompute nextRunAtMs on job update](https://github.com/openclaw/openclaw/pull/28136)

7190. [fix\(bluebubbles\): add staleness gate and GUID dedup for inbound messages](https://github.com/openclaw/openclaw/pull/31159)

7191. [fix\(cron\): retry rename on EBUSY and fall back to copyFile on Windows](https://github.com/openclaw/openclaw/pull/16932)

7192. [UI/Channels: merge built-in channels with custom ones, custom first](https://github.com/openclaw/openclaw/pull/28537)

7193. [fix\(daemon\): include OPENCLAW GATEWAY TOKEN in node service environment](https://github.com/openclaw/openclaw/pull/31140)

7194. [fix\(ui\): persist delivery mode "none" in cron editor](https://github.com/openclaw/openclaw/pull/31129)

7195. [fix\(ui\): persist cron delivery mode none when editing jobs](https://github.com/openclaw/openclaw/pull/31111)

7196. [fix\(cli\): exit with correct code in cron run based on job result](https://github.com/openclaw/openclaw/pull/31121)

7197. [Control UI/Cron: persist delivery mode none on edit](https://github.com/openclaw/openclaw/pull/31114)

7198. [fix: align fs workspaceOnly default with documented policy](https://github.com/openclaw/openclaw/pull/31128)

7199. [test\(cron-cli\): assert cron.update patch schedule.staggerMs on edit](https://github.com/openclaw/openclaw/pull/21190)

7200. [fix\(cron\): recover flat patch params for update action and fix schema](https://github.com/openclaw/openclaw/pull/23221)

7201. [fix\(cron\): recover flat patch params for update action and fix schema \(openclaw 23221\) thanks @charojo](https://github.com/openclaw/openclaw/commit/757e09fe43502bbcea3faac2fc0e49e067f5a22f)

7202. [fix\(routing\): treat peer.kind group and channel as equivalent in bindings](https://github.com/openclaw/openclaw/pull/31135)

7203. [fix\(exec\): enhance Windows compatibility for npm commands](https://github.com/openclaw/openclaw/pull/30410)

7204. [test\(cron\): add Asia/Shanghai year-regression coverage \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30565)

7205. [docs\(zh-CN\): refine memory.md and exec-host.md Chinese translations](https://github.com/openclaw/openclaw/pull/30070)

7206. [fix\(control-ui\): make cron edit panel sticky and scrollable on desktop \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30829)

7207. [fix\(ui\): make cron edit panel scrollable on desktop](https://github.com/openclaw/openclaw/pull/30353)

7208. [build: replace bash script with cross-platform node script for a2ui bundling](https://github.com/openclaw/openclaw/pull/19905)

7209. [Node install: persist gateway token in service env](https://github.com/openclaw/openclaw/pull/31122)

7210. [docs\(security\): document sessions spawn sandbox require hardening](https://github.com/openclaw/openclaw/commit/f8459ef46cff2ac9d6f212bf4a6d3536d6f6994d)

7211. [fix: allow docker cli container to connect to gateway](https://github.com/openclaw/openclaw/pull/12504)

7212. [fix\(security\): harden root-scoped writes against symlink races](https://github.com/openclaw/openclaw/commit/710004e011fd587d0f79426a6c8224d023d3bc50)

7213. [fix: strip trailing NO REPLY token from substantive replies](https://github.com/openclaw/openclaw/pull/31055)

7214. [Reply: strip trailing NO REPLY tokens before delivery](https://github.com/openclaw/openclaw/pull/31062)

7215. [Auto-reply: strip NO REPLY markers in mixed text replies](https://github.com/openclaw/openclaw/pull/31109)

7216. [fix\(edit\): return accurate error for paths outside workspace root](https://github.com/openclaw/openclaw/pull/30752)

7217. [fix\(edit-tool\): return accurate error for paths outside workspace root](https://github.com/openclaw/openclaw/pull/30753)

7218. [feat\(slack\): add modal lifecycle actions \(open/push/update\) and harden interaction routing \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/22084)

7219. [fix: pass agentDir to runEmbeddedPiAgent in cron isolated sessions](https://github.com/openclaw/openclaw/pull/22707)

7220. [fix\(cron\): fail fast on invalid cron store ids and add 29757 replay harness](https://github.com/openclaw/openclaw/pull/30017)

7221. [Cron Tool Hardening: Normalize Gateway Params and Enforce Valid Schema Mapping](https://github.com/openclaw/openclaw/pull/18743)

7222. [fix: migrate legacy cron jobId field to id on store load](https://github.com/openclaw/openclaw/pull/26180)

7223. [CLI: avoid plugin preload for health --json route](https://github.com/openclaw/openclaw/pull/31108)

7224. [fix\(gateway\): support wildcard in controlUi.allowedOrigins for remote access \( 31088\)](https://github.com/openclaw/openclaw/commit/1636f7ff5fd78afc1bd7bc80a7970478d0821138)

7225. [fix\(signal\): prevent sentTranscript sync messages from bypassing loop protection \( 31093\)](https://github.com/openclaw/openclaw/commit/654f63e8f83f1b9c3525ef2cde7aaf39b065bfbd)

7226. [fix: deliver subagent completion announces to Slack without invalid thread ts \( 31105\)](https://github.com/openclaw/openclaw/commit/6a1eedf10b1b1cbdd25a2d6c8cc24b06b303ebd1)

7227. [fix: handle CLI session expired errors gracefully instead of crashing gateway \( 31090\)](https://github.com/openclaw/openclaw/commit/ed86252aa5a514728a116ad9a9c9d43db41fcc65)

7228. [fix\(security\): enforce sandbox inheritance for sessions spawn](https://github.com/openclaw/openclaw/commit/b9aa2d436b757d2bd96c8bbaec35dbc1edf4dfb1)

7229. [fix\(agents\): avoid TPM false positives in failover classification \(AI-assisted\)](https://github.com/openclaw/openclaw/pull/31007)

7230. [fix\(security\): block private-network web search citation redirects](https://github.com/openclaw/openclaw/commit/085c23ce5a26ecfc6d2bf9d439ecb41f53173f81)

7231. [chore\(format\): swiftformat host env and exec approvals](https://github.com/openclaw/openclaw/pull/31115)

7232. [Fixes minor security vulnerability \( 30948\)](https://github.com/openclaw/openclaw/pull/30951)

7233. [fix: prevent homoglyph attacks in external contents security check](https://github.com/openclaw/openclaw/pull/30979)

7234. [fix: add requireAgentId to block sessions spawn without explicit agen…](https://github.com/openclaw/openclaw/pull/29380)

7235. [feat\(scripts\): add Python data analysis toolkit for cron/session telemetry \(AI-assisted\)](https://github.com/openclaw/openclaw/pull/31006)

7236. [feat : add skill usage telemetry support](https://github.com/openclaw/openclaw/pull/23544)

7237. [Fixes minor security vulnerability \( 30948\) \( 30951\)](https://github.com/openclaw/openclaw/commit/b81e1b902da1855b9852210ef8acb13f1d8feefd)

7238. [Doctor: warn when Linux state dir is on SD/eMMC mounts](https://github.com/openclaw/openclaw/pull/31033)

7239. [refactor\(security\): unify webhook guardrails across channels](https://github.com/openclaw/openclaw/commit/3a68c56264bb42677c6bd38f487f3bc7d6c573bb)

7240. [fix\(discord\): recover stalled websocket reconnects after close \( 30514\)](https://github.com/openclaw/openclaw/pull/30530)

7241. [security: strengthen Unicode normalization in external-content markers](https://github.com/openclaw/openclaw/pull/31089)

7242. [fix\(security\): harden webhook memory guards across channels](https://github.com/openclaw/openclaw/commit/43cad8268d46a3663c79be831f2cacb015114882)

7243. [fix\(config\): reject non-loopback bind patches when tailscale serve/funnel is enabled](https://github.com/openclaw/openclaw/pull/30910)

7244. [Gateway: require auth on all plugin HTTP routes](https://github.com/openclaw/openclaw/pull/29198)

7245. [docs\(changelog\): add missing contributor credits for 2026.3.1](https://github.com/openclaw/openclaw/pull/31079)

7246. [fix\(gateway\): land access/auth/config migration cluster](https://github.com/openclaw/openclaw/commit/53d10f8688b467a9290990e86c496063158affa3)

7247. [\[Bug/Performance\]: Large injected context makes local models \(Ollama\) slow even on powerful hardware — would love to...](https://github.com/openclaw/openclaw/issues/30983)

7248. [Control UI fails with ⁠ device-required ⁠ behind local HTTPS reverse proxy even with ⁠ dangerouslyDisableDeviceAuth t...](https://github.com/openclaw/openclaw/issues/30092)

7249. [\[Feature\]: Add pre-LLM tool result sanitization hook for deterministic policy enforcement](https://github.com/openclaw/openclaw/issues/29132)

7250. [fix\(agents\): avoid blank tool names from stream trim](https://github.com/openclaw/openclaw/pull/30769)

7251. [fix\(agents\): repair persisted blank toolResult names in session replay \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30881)

7252. [fix\(agents\): normalize live tool-call aliases before dispatch](https://github.com/openclaw/openclaw/pull/30620)

7253. [fix\(plugins\): prioritize bundled plugin over auto-discovered global duplicates](https://github.com/openclaw/openclaw/pull/29710)

7254. [fix\(docker\): harden file permissions for extensions dirs in image](https://github.com/openclaw/openclaw/pull/30281)

7255. [docs\(changelog\): note skills security hardening](https://github.com/openclaw/openclaw/commit/a0d2f6e4feb52fce6a28f22040eb6d471c97d225)

7256. [fix\(docker\): harden /app/extensions permissions to 755 \( 30191\)](https://github.com/openclaw/openclaw/commit/577f2fa54080d3accaef5f40fa54dc38d4750694)

7257. [fix\(docker\): harden /app/extensions permissions to 755](https://github.com/openclaw/openclaw/pull/30191)

7258. [Make openclaw-cli be in the same bridge host as openclaw-gateway](https://github.com/openclaw/openclaw/pull/27694)

7259. [fix\(docker\): share network namespace between cli and gateway containers](https://github.com/openclaw/openclaw/pull/25170)

7260. [fix\(docker\): share gateway network namespace for CLI connectivity](https://github.com/openclaw/openclaw/pull/28605)

7261. [Version label can be pinned by stale OPENCLAW BUNDLED VERSION env override](https://github.com/openclaw/openclaw/issues/30934)

7262. [fix\(security\): harden clawlog command execution](https://github.com/openclaw/openclaw/commit/6c5633598eb11cf04c830be2cad6a9fa242cfe68)

7263. [fix\(android\): authenticate WebView requests to gateway canvas endpoints](https://github.com/openclaw/openclaw/pull/30415)

7264. [Docs: add all unlisted docs routes to navigation](https://github.com/openclaw/openclaw/pull/31027)

7265. [\[Feature\]: Gateway should detect and warn about silently conflicting exec/sandbox/elevated configurations at startup](https://github.com/openclaw/openclaw/issues/31036)

7266. [Memory Search](https://github.com/openclaw/openclaw/pull/26009)

7267. [fix\(security\): harden inbound metadata sentinel stripping](https://github.com/openclaw/openclaw/commit/b99666a47aef81b62b0ad8ff37ad3fd42f8c3df7)

7268. [feat: verification debt tracking module](https://github.com/openclaw/openclaw/pull/31054)

7269. [ci: add GitHub Actions workflow for Android app builds](https://github.com/openclaw/openclaw/pull/30364)

7270. [doctor: warn on macOS cloud-synced state directories](https://github.com/openclaw/openclaw/pull/31004)

7271. [fix\(security\): harden sandbox novnc observer flow](https://github.com/openclaw/openclaw/commit/002539c01e04411453994ab369f4444824472f23)

7272. [fix: resolve {model} in responsePrefix at message-send time \( 30482\)](https://github.com/openclaw/openclaw/pull/31029)

7273. [feat: OpenAI Responses API WebSocket mode for multi-tool-call acceleration](https://github.com/openclaw/openclaw/pull/24911)

7274. [docs\(security\): clarify local link-priming reports as out-of-scope](https://github.com/openclaw/openclaw/commit/a374325fc2edd64bc1fd22873fef84e46cd4f1eb)

7275. [Compaction safeguard ignores provider contextWindow config override](https://github.com/openclaw/openclaw/issues/17744)

7276. [agents: switch default provider from anthropic to hanzo](https://github.com/openclaw/openclaw/pull/31018)

7277. [Switch default provider from anthropic to hanzo with zen4 model](https://github.com/openclaw/openclaw/pull/31017)

7278. [fix\(docker\): normalize plugin directory perms \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30556)

7279. [fix\(cron\): return accepted run ticket and reconcile timeout \(AI-assisted\)](https://github.com/openclaw/openclaw/pull/29546)

7280. [fix\(gateway\): prevent /api/ routes from returning SPA HTML when basePath is empty](https://github.com/openclaw/openclaw/pull/30333)

7281. [fix\(security\): redact secrets from tool results before JSONL persistence](https://github.com/openclaw/openclaw/pull/8322)

7282. [fix: support snake case 'tool use' in transcript repair \( 8264\)](https://github.com/openclaw/openclaw/pull/8270)

7283. [feat\(typing\): gateway-level TTL coordinator for typing indicators \( 27138\)](https://github.com/openclaw/openclaw/pull/30960)

7284. [fix\(security\): harden zip extraction and hook token comparison](https://github.com/openclaw/openclaw/pull/7317)

7285. [docs: improve Slack setup and troubleshooting guide](https://github.com/openclaw/openclaw/pull/5036)

7286. [docs: add official Development section with codebase analysis docs](https://github.com/openclaw/openclaw/pull/25531)

7287. [docs: add developer reference for AI-assisted code review and validation](https://github.com/openclaw/openclaw/pull/17366)

7288. [fix\(telegram\): prevent silent message loss across all streamMode settings](https://github.com/openclaw/openclaw/pull/19041)

7289. [fix\(sessions\): normalize absolute sessionFile paths for v2026.2.12 compatibility](https://github.com/openclaw/openclaw/pull/15323)

7290. [fix: sandbox write fails for existing subdirectories \(mkdirp boundary check\)](https://github.com/openclaw/openclaw/pull/30610)

7291. [fix: strip trailing NO REPLY token from substantive messages](https://github.com/openclaw/openclaw/pull/30987)

7292. [CLI: reduce startup overhead for health and status --json](https://github.com/openclaw/openclaw/pull/30940)

7293. [feat\(slack\): Add slackApiUrl config option for custom API endpoint](https://github.com/openclaw/openclaw/pull/30985)

7294. [fix\(security\): enforce auth for abort triggers and models](https://github.com/openclaw/openclaw/commit/3a93a7bb1e47070a010cc190d005daa2ada8f0e5)

7295. [feat\(slack\): Add SLACK API URL env var and slackApiUrl config for custom API endpoints](https://github.com/openclaw/openclaw/pull/30926)

7296. [CI: remove Vitest JSON report artifacts](https://github.com/openclaw/openclaw/pull/30976)

7297. [CLI routes: preload plugins for status security parity](https://github.com/openclaw/openclaw/commit/266084f4c8eeefee1f8dec6e34879b5d39a1eae1)

7298. [feat\(slack\): track thread participation for implicit mentions](https://github.com/openclaw/openclaw/pull/19419)

7299. [\[Bug\]: Isolated sessions \(cron/subagents\) cannot access built-in provider env vars from openclaw.json](https://github.com/openclaw/openclaw/issues/29886)

7300. [fix\(test\): use path.resolve in tilde expansion test for Windows compat](https://github.com/openclaw/openclaw/pull/30889)

7301. [Status command: parallelize JSON security audit](https://github.com/openclaw/openclaw/commit/b0a73ae77384248ad1166242eb1270e31cbf0580)

7302. [\[Security\] Accessibility permissions requested for 'node' exposes all npm packages to GUI automation](https://github.com/openclaw/openclaw/issues/7227)

7303. [fix: resolve symlinked workspace bootstrap files pointing outside boundary](https://github.com/openclaw/openclaw/pull/29193)

7304. [30001 - style: Adjust agent editor layout alignment and textarea dimensions within the agent files editor.](https://github.com/openclaw/openclaw/pull/30007)

7305. [fix\(discovery\): propagate TLS fingerprint through gateway discovery chain](https://github.com/openclaw/openclaw/pull/15907)

7306. [agents: guard pre-send history against context overflow](https://github.com/openclaw/openclaw/pull/30901)

7307. [fix\(cron\): quarantine malformed jobs and harden cron UI payload rendering](https://github.com/openclaw/openclaw/pull/24713)

7308. [Gateway should reject gateway.bind changes that conflict with Tailscale serve mode](https://github.com/openclaw/openclaw/issues/30893)

7309. [feat: configurable announceHeader for subagent completion messages](https://github.com/openclaw/openclaw/pull/30805)

7310. [fix\(macos\): Prevent duplicate menu bar icons on macOS 26.3 when using wss: to gateway on local net with self-signed cert](https://github.com/openclaw/openclaw/pull/30856)

7311. [fix\(slack\): use thread-level sessions for channels to prevent context mixing \( 10686\)](https://github.com/openclaw/openclaw/commit/11d34700c0fe828c91e393ea5a9e877d96619e98)

7312. [\[Regression Bug\]: Apple Notes write permission blocked despite Automation toggle enabled \(macOS\)](https://github.com/openclaw/openclaw/issues/29983)

7313. [\[RFC\] Native Tezit Protocol Integration — Encrypted File Sharing for Agents](https://github.com/openclaw/openclaw/issues/30852)

7314. [feat\(slack\): add download-file action for on-demand file attachment access](https://github.com/openclaw/openclaw/pull/24723)

7315. [fix\(discord,slack\): add SSRF policy for media downloads in proxy environments](https://github.com/openclaw/openclaw/pull/25475)

7316. [fix\(slack\): keep replies flowing for oversized file uploads](https://github.com/openclaw/openclaw/pull/20479)

7317. [Slack onboarding: improve token help note with manifest option](https://github.com/openclaw/openclaw/pull/28110)

7318. [fix\(memory\): expose index concurrency as config option](https://github.com/openclaw/openclaw/pull/20149)

7319. [fix\(macos\): prevent gateway and browser throttling during screen lock](https://github.com/openclaw/openclaw/pull/29916)

7320. [feat\(feishu\): expose Feishu send APIs via plugin-sdk and runtime for plugins](https://github.com/openclaw/openclaw/pull/30637)

7321. [Add new file 123 with initial content](https://github.com/openclaw/openclaw/pull/28382)

7322. [Slack: redact and cap interaction system events](https://github.com/openclaw/openclaw/pull/28982)

7323. [feat\(slack\): per-thread session isolation for DM auto-threading](https://github.com/openclaw/openclaw/pull/26849)

7324. [feat\(cron\): add failure destination support for cron job notifications](https://github.com/openclaw/openclaw/pull/29145)

7325. [Fix/slack bot message attachments](https://github.com/openclaw/openclaw/pull/27634)

7326. [Feat\(slack\): add Canvas content reading support](https://github.com/openclaw/openclaw/pull/18752)

7327. [fix: return placeholder for failed Slack file downloads instead of silently dropping \( 25064\)](https://github.com/openclaw/openclaw/pull/25105)

7328. [feat\(slack\): track thread participation for auto-reply without @mention](https://github.com/openclaw/openclaw/pull/29165)

7329. [fix\(typing\): re-check closed after async fireStart to prevent leaked …](https://github.com/openclaw/openclaw/pull/30815)

7330. [feat\(tts\): integrate qwen3-tts-fastapi across command, gateway, and discord](https://github.com/openclaw/openclaw/pull/24547)

7331. [fix\(cron\): handle sessions list cron model override](https://github.com/openclaw/openclaw/pull/21279)

7332. [fix\(slack\): resolve replyToMode per-message using chat type](https://github.com/openclaw/openclaw/pull/24717)

7333. [security\(slack\): fail closed for explicit empty channel user allowlists](https://github.com/openclaw/openclaw/pull/26032)

7334. [security\(slack\): isolate room slash auth from DM pairing-store entries](https://github.com/openclaw/openclaw/pull/26052)

7335. [security\(slack\): isolate room text-command auth from DM pairing-store entries](https://github.com/openclaw/openclaw/pull/26098)

7336. [security\(slack\): scope pairing-store auth to accountId](https://github.com/openclaw/openclaw/pull/26735)

7337. [fix\(slack\): skip monitor startup for disabled accounts \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30592)

7338. [Telegram: avoid process-wide undici dispatcher mutation](https://github.com/openclaw/openclaw/pull/28967)

7339. [fix\(webchat\): preserve fallback recovery chat routing](https://github.com/openclaw/openclaw/pull/30412)

7340. [Community plugins - Add QQbot](https://github.com/openclaw/openclaw/pull/29898)

7341. [fix\(matrix\): fix DM routing, MSC3916 media, m.mentions, message buffering, and hot-reload allowlist](https://github.com/openclaw/openclaw/pull/30679)

7342. [security: detect injection patterns in memory files before indexing](https://github.com/openclaw/openclaw/pull/30758)

7343. [fix\(sessions\): set transcriptPath to agent sessions directory](https://github.com/openclaw/openclaw/pull/24775)

7344. [Slack: harden slash and interactions ingress checks](https://github.com/openclaw/openclaw/pull/29091)

7345. [\[Feature\]: WebChat: Add file upload support for documents \(PDF, Word, TXT\)](https://github.com/openclaw/openclaw/issues/30759)

7346. [Slack: honor SLACK USER TOKEN env](https://github.com/openclaw/openclaw/pull/26518)

7347. [fix\(slack\): streaming: false now disables all streaming including draft preview](https://github.com/openclaw/openclaw/pull/23819)

7348. [fix: Slack streaming: false resolves to "off" instead of "partial"](https://github.com/openclaw/openclaw/pull/26173)

7349. [fix\(compaction\): clear stale usage.totalTokens after compaction to prevent double-compact](https://github.com/openclaw/openclaw/pull/26529)

7350. [feat\(tts\): expose full OpenAI speech config and streaming support](https://github.com/openclaw/openclaw/pull/30751)

7351. [Issues: unify bug form and subtype auto-labeling](https://github.com/openclaw/openclaw/pull/30733)

7352. [fix\(security\): remove post-compaction audit injection message](https://github.com/openclaw/openclaw/pull/28507)

7353. [fix\(slack\): treat HTTP mode accounts as configured \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30571)

7354. [feat\(telegram\): add native exec approval support with inline buttons](https://github.com/openclaw/openclaw/pull/24104)

7355. [chore\(deps\): bump androidx.test.uiautomator:uiautomator from 2.4.0-alpha06 to 2.4.0-beta01 in /apps/android](https://github.com/openclaw/openclaw/pull/28894)

7356. [Slack: preserve per-thread context and consistent thread replies](https://github.com/openclaw/openclaw/pull/19083)

7357. [fix\(slack\): resolve replyToModeByChatType in main message handler](https://github.com/openclaw/openclaw/pull/27364)

7358. [i18n: add zh-CN for cron page and validation errors](https://github.com/openclaw/openclaw/pull/29315)

7359. [fix\(feishu\): extend sendText auto-detection to support document and media files](https://github.com/openclaw/openclaw/pull/30648)

7360. [Cron: drain pending writes before reading run log](https://github.com/openclaw/openclaw/pull/25416)

7361. [fix\(matrix\): avoid member-count based direct room inference \( 30645\)](https://github.com/openclaw/openclaw/pull/30664)

7362. [fix\(cron\): avoid mislabeling heartbeat acks as cron events](https://github.com/openclaw/openclaw/pull/29258)

7363. [fix: cron announce response prefix, issue 29600](https://github.com/openclaw/openclaw/pull/29687)

7364. [fix\(cron\): deduplicate event text in cron heartbeat prompt](https://github.com/openclaw/openclaw/pull/22351)

7365. [fix\(ui-cron\): include configured model suggestions for scheduled jobs](https://github.com/openclaw/openclaw/pull/29709)

7366. [daemon: reduce launchd throttle interval to 10s](https://github.com/openclaw/openclaw/pull/29930)

7367. [feat\(control-ui\): add runtime runs filters in cron tab](https://github.com/openclaw/openclaw/pull/21644)

7368. [fix\(ui\): move cron run history inline into job cards](https://github.com/openclaw/openclaw/pull/22103)

7369. [feat\(ui\): add Edit button for cron jobs in Control UI \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/17606)

7370. [feat\(cron\): add UI edit flow for existing scheduled jobs](https://github.com/openclaw/openclaw/pull/20368)

7371. [fix\(exec\): append /usr/sbin and /sbin to PATH fallback on Linux](https://github.com/openclaw/openclaw/pull/30505)

7372. [Feature/cron tool control](https://github.com/openclaw/openclaw/pull/20559)

7373. [Expose Telegram message id in inbound metadata \(like Discord\)](https://github.com/openclaw/openclaw/issues/30649)

7374. [fix\(cron\): guard list sorting against malformed legacy jobs](https://github.com/openclaw/openclaw/pull/28896)

7375. [feat: expand ~ \(tilde\) to home directory in file tools \(read/write/edit\)](https://github.com/openclaw/openclaw/pull/29779)

7376. [fix\(cron\): add retry policy for one-shot jobs on transient errors \( 24355\)](https://github.com/openclaw/openclaw/pull/24435)

7377. [fix\(cron\): treat transient tool error payloads as recoverable](https://github.com/openclaw/openclaw/pull/29527)

7378. [fix\(cron\): normalize legacy jobId field to id in cron store and UI](https://github.com/openclaw/openclaw/pull/25999)

7379. [fix\(cron\): migrate legacy schedule cron fields on load](https://github.com/openclaw/openclaw/pull/28889)

7380. [feat: add PostgreSQL as an alternative datastore backend](https://github.com/openclaw/openclaw/pull/29008)

7381. [\[Regression Bug\]: Telegram bot commands fail with "permission denied" for browser/crawling tools \(Works perfectly on...](https://github.com/openclaw/openclaw/issues/30609)

7382. [fix\(telegram\): preserve original filename for document and audio uploads](https://github.com/openclaw/openclaw/pull/30617)

7383. [fix\(exec\): apply default timeout to backgrounded exec sessions](https://github.com/openclaw/openclaw/pull/28683)

7384. [fix\(bluebubbles\): honor explicit chat guid targets](https://github.com/openclaw/openclaw/pull/26938)

7385. [Gateway: allow remote ws URL when SSH transport is configured](https://github.com/openclaw/openclaw/pull/26406)

7386. [fix: implement boot-time patch for Anthropic thinking blocks API signature \( 27825\)](https://github.com/openclaw/openclaw/pull/27965)

7387. [fix\(whatsapp\): send unavailable presence on connect to preserve phone notifications](https://github.com/openclaw/openclaw/pull/30287)

7388. [Add Azure AI Foundry support and improve SSE connection handling](https://github.com/openclaw/openclaw/pull/30572)

7389. [CLI: fix nodes status version/path + JSON output](https://github.com/openclaw/openclaw/pull/30573)

7390. [feat\(tts\): add /tts voice override for ElevenLabs](https://github.com/openclaw/openclaw/pull/29673)

7391. [Feature: outbound recipient allowlist for Telegram accounts \(allowTo\)](https://github.com/openclaw/openclaw/issues/30560)

7392. [Hooks: Add support for message:received event to enable channel-level automation](https://github.com/openclaw/openclaw/issues/30553)

7393. [fix: clear delivery routing state when creating isolated cron sessions](https://github.com/openclaw/openclaw/pull/27778)

7394. [fix\(discord\): allowlist Discord CDN hostnames in SSRF policy for media downloads](https://github.com/openclaw/openclaw/pull/30542)

7395. [fix: deliver steered user replies swallowed by HEARTBEAT OK discard](https://github.com/openclaw/openclaw/pull/30304)

7396. [fix\(agents\): track provider-level cooldown for profileless auth \(aws-sdk\)](https://github.com/openclaw/openclaw/pull/30481)

7397. [fix: session status tool shows correct thinking/verbose/reasoning levels](https://github.com/openclaw/openclaw/pull/30129)

7398. [Feishu: recover from withdrawn reply targets](https://github.com/openclaw/openclaw/pull/29980)

7399. [Feishu: honor defaultAccount for tool fallback](https://github.com/openclaw/openclaw/pull/29961)

7400. [security\(telegram\): gate channel post commands by explicit allowFrom](https://github.com/openclaw/openclaw/pull/28243)

7401. [security\(thread-ownership\): fail closed on verifier errors](https://github.com/openclaw/openclaw/pull/28241)

7402. [feat: add security-guard extension — agentic safety guardrails](https://github.com/openclaw/openclaw/pull/17273)

7403. [feat: add Windows Tauri app with onboarding wizard and CI/CD](https://github.com/openclaw/openclaw/pull/29653)

7404. [feat\(extension\): add cost-guard — budget enforcement and cost alerts](https://github.com/openclaw/openclaw/pull/17449)

7405. [fix: handle CORS preflight OPTIONS requests in browser relay](https://github.com/openclaw/openclaw/pull/23962)

7406. [fix\(logging\): expand tilde in logging.file config path](https://github.com/openclaw/openclaw/pull/30417)

7407. [security\(browser\): block writable symlink path escapes](https://github.com/openclaw/openclaw/pull/26073)

7408. [security\(fs-safe\): block root hardlink containment bypass](https://github.com/openclaw/openclaw/pull/26060)

7409. [fix\(build\): fail release-check when plugin-sdk runtime exports are missing](https://github.com/openclaw/openclaw/pull/28227)

7410. [fix\(browser\): accept url parameter for open and navigate](https://github.com/openclaw/openclaw/pull/29202)

7411. [\[Bug\]: Security audit falsely reports “UFW not found” when ufw is installed in /usr/sbin but sbin not in PATH](https://github.com/openclaw/openclaw/issues/30361)

7412. [\[Feature Request\] Add file upload button and model/skill selection menu to WebChat UI](https://github.com/openclaw/openclaw/issues/30389)

7413. [fix: prevent crash on undefined totalTokens](https://github.com/openclaw/openclaw/pull/29743)

7414. [docs\(zh-CN\): add prompt-caching reference page](https://github.com/openclaw/openclaw/pull/30259)

7415. [fix: respect HTTP PROXY/HTTPS PROXY env vars for undici fetch](https://github.com/openclaw/openclaw/pull/19660)

7416. [\[Feature\]: Plugin configuration injection protocol for sandbox containers](https://github.com/openclaw/openclaw/issues/30334)

7417. [AWS Bedrock parser fails with 'text field is blank' error](https://github.com/openclaw/openclaw/issues/30117)

7418. [\[Bug\] Onboard flow incorrectly copies official Feishu plugin to workspace causing duplicate loading](https://github.com/openclaw/openclaw/issues/30321)

7419. [\[Bug\]: Wizard auto-runs during gateway restart, overwriting working config](https://github.com/openclaw/openclaw/issues/30320)

7420. [test PR analysis](https://github.com/openclaw/openclaw/pull/30317)

7421. [chore\(deps\): bump actions/stale from 9 to 10](https://github.com/openclaw/openclaw/pull/28887)

7422. [\[Feature\]: Add Korean \(ko\) locale + expand i18n coverage to all Control UI pages](https://github.com/openclaw/openclaw/issues/30307)

7423. [Model switch via sessions.patch can show stale model tag due to session store cache race condition](https://github.com/openclaw/openclaw/issues/9776)

7424. [PowerShell 7 Support Fix for Windows](https://github.com/openclaw/openclaw/issues/9629)

7425. [\[Bug\]: Docker build runs unverified remote Bun installer](https://github.com/openclaw/openclaw/issues/9479)

7426. [\[Bug\]: GitHub tarball dependency lacks integrity verification in pnpm-lock](https://github.com/openclaw/openclaw/issues/9475)

7427. [Feature/aeon memory plugin](https://github.com/openclaw/openclaw/pull/20791)

7428. [feat\(tts\): add Fish Audio provider with full docs, tests & gateway support](https://github.com/openclaw/openclaw/pull/20794)

7429. [🛡️ \[RFC\] WhatsApp Guardian: AI-powered message filtering layer](https://github.com/openclaw/openclaw/issues/9003)

7430. [Agent system prompt leaks API key to end users](https://github.com/openclaw/openclaw/issues/20912)

7431. [Bug: Skill env overrides can leak into subsequent runs](https://github.com/openclaw/openclaw/issues/8966)

7432. [Feature request: configurable spawnTimeoutMs for sub-agent spawns](https://github.com/openclaw/openclaw/issues/15160)

7433. [Media: clean URL temp files on failed saves](https://github.com/openclaw/openclaw/pull/29020)

7434. [\[Bug\]: Playwright download suggested filename allows path traversal writes](https://github.com/openclaw/openclaw/issues/8696)

7435. [\[macOS\] Screen recording fails: "No displays available for screen recording"](https://github.com/openclaw/openclaw/issues/8618)

7436. [\[Bug\]: web search tool ignores configured provider and always tries to use Brave Search](https://github.com/openclaw/openclaw/issues/8568)

7437. [\[Bug\]: Sandbox browser runs Chromium as root with --no-sandbox](https://github.com/openclaw/openclaw/issues/8566)

7438. [feat: add Gemini 3.1 Pro \(low/high reasoning\) model support](https://github.com/openclaw/openclaw/pull/21257)

7439. [Bug: Keychain write uses hardcoded account name, causing sync failure with Claude Code](https://github.com/openclaw/openclaw/issues/8447)

7440. [\[OAuth\] Refresh token reuse errors cause extended provider outages](https://github.com/openclaw/openclaw/issues/8405)

7441. [Flaky test: chutes-oauth.test.ts fails intermittently with 'bad port' error](https://github.com/openclaw/openclaw/issues/8337)

7442. [Unknown model errors bypass fallback chain \(thrown as plain Error, not FailoverError\)](https://github.com/openclaw/openclaw/issues/21107)

7443. [\[Bug\]: Persistent Telegram Connection Instability](https://github.com/openclaw/openclaw/issues/8110)

7444. [openclaw plugins install hangs indefinitely](https://github.com/openclaw/openclaw/issues/7662)

7445. [fix: treat ws:// to Tailscale addresses as secure when bind tailnet](https://github.com/openclaw/openclaw/pull/21256)

7446. [\[Bug\]: Gemini batch API calls lack individual timeouts, can hang indefinitely](https://github.com/openclaw/openclaw/issues/6852)

7447. [Matrix: skip initial send queue delay](https://github.com/openclaw/openclaw/pull/29207)

7448. [Bug: resolveAgentRoute does not normalize input peer.kind, causing binding mismatch for "dm" vs "direct"](https://github.com/openclaw/openclaw/issues/22730)

7449. [\[Bug\]: Telegram media download fails after v2026.2.22 - SSRF blocks 198.18.x.x](https://github.com/openclaw/openclaw/issues/24973)

7450. [Apple PIM CLI — Native macOS Calendar, Reminders, Contacts, and Mail.app tools via Swift CLIs](https://github.com/openclaw/openclaw/pull/21497)

7451. [\[Bug\]: Claude models via Cloud Code Assist fail with "Unknown name patternProperties" \(400\) since 2026.2.17](https://github.com/openclaw/openclaw/issues/19860)

7452. [Fastmail CLI — Fastmail email, contacts, and calendar tools \(36 tools, 5-7x token savings\)](https://github.com/openclaw/openclaw/pull/21505)

7453. [\[Bug\]: PR 20597 Incomplete — message id Still Injected Into System Prompt via buildInboundMetaSystemPrompt\(\) in Three...](https://github.com/openclaw/openclaw/issues/21785)

7454. [\[Bug\]: BlueBubbles: inbound attachment download blocked by SSRF guard on same-host \(localhost\) setup](https://github.com/openclaw/openclaw/issues/24457)

7455. [docs: add Manifest to community plugins](https://github.com/openclaw/openclaw/pull/21605)

7456. [Feature: Two-Tier Model Routing for Task-Based Intelligence Delegation](https://github.com/openclaw/openclaw/issues/6421)

7457. [\[Bug\]: Config schema rejects numeric meta.lastTouchedAt written by agent](https://github.com/openclaw/openclaw/issues/25487)

7458. [WhatsApp groupAllowFrom doesn't filter senders in 2026.2.22](https://github.com/openclaw/openclaw/issues/24670)

7459. [Pairing scope-upgrade loop: repeated 'pairing required' reconnects for same device](https://github.com/openclaw/openclaw/issues/21688)

7460. [\[Bug\]: Approval Service Permanently Hung with Timeouts After Security Update \(IDs: ac4db7de, 5ee78640\)](https://github.com/openclaw/openclaw/issues/21083)

7461. [\[Bug\]: telegram plugin not available.](https://github.com/openclaw/openclaw/issues/24718)

7462. [\[Bug\]: Related to 22176 \(which was fixed 2 days ago for approval prompts\). This appears to be a regression from that...](https://github.com/openclaw/openclaw/issues/25735)

7463. [CLI usage labels: Codex second window shows 'Day' but appears to be weekly](https://github.com/openclaw/openclaw/issues/25796)

7464. [CLI usage labels: Codex second window appears weekly but labeled 'Day'](https://github.com/openclaw/openclaw/issues/25797)

7465. [CLI usage labels: Codex second window appears weekly but labeled “Day”](https://github.com/openclaw/openclaw/issues/25802)

7466. [Security Scanner False Positive: x402 Payment Plugins Flagged as env-harvesting](https://github.com/openclaw/openclaw/issues/11222)

7467. [\[AI-Assisted\] Sandbox: add support for env file in Docker sandboxes](https://github.com/openclaw/openclaw/pull/21756)

7468. [\[Bug\]\[Mattermost\]: Inbound attachments on private baseUrl need explicit SSRF policy alignment](https://github.com/openclaw/openclaw/issues/25650)

7469. [\[Security\] validateHostEnv should also validate baseEnv \(process.env\)](https://github.com/openclaw/openclaw/issues/9792)

7470. [\[Bug\]: sessions spawn direct completion delivery ignores ANNOUNCE SKIP](https://github.com/openclaw/openclaw/issues/25800)

7471. [\[Bug\]: Cron tool not registered — "Tool not available: cron" \(v2026.2.23\)](https://github.com/openclaw/openclaw/issues/25656)

7472. [Update update clawdbot.md with development note](https://github.com/openclaw/openclaw/pull/21829)

7473. [Feature Request: Recursive sub-agent spawning \(sub-agents spawning sub-agents\)](https://github.com/openclaw/openclaw/issues/11114)

7474. [GLM-5 model switching fails for main agent \(works for other agents\)](https://github.com/openclaw/openclaw/issues/15716)

7475. [\[Bug\]: Issue: Discord Gateway fetch failed in WSL \(Node fetch doesn’t respect proxy, undici ProxyAgent works\)](https://github.com/openclaw/openclaw/issues/25507)

7476. [Config schema missing maxSpawnDepth and maxChildrenPerAgent for nested sub-agents](https://github.com/openclaw/openclaw/issues/17877)

7477. [Nested sub-agents: config/schema mismatch + sessions spawn unavailable in sub-agent runtime](https://github.com/openclaw/openclaw/issues/18217)

7478. [Discord voice: Failed to decrypt audio input \(DecryptionFailed\)](https://github.com/openclaw/openclaw/issues/24883)

7479. [fix: guard against undefined snapshot.skills in applySkillEnvOverride…](https://github.com/openclaw/openclaw/pull/21883)

7480. [Feature Request: Add daveEncryption config option for Discord voice](https://github.com/openclaw/openclaw/issues/23890)

7481. [fix\(telegram\): auto-detect captionable messages for editMessageCaption](https://github.com/openclaw/openclaw/pull/21898)

7482. [Bug: LocalMediaAccessError on Windows due to fstat/lstat dev mismatch in openVerifiedLocalFile](https://github.com/openclaw/openclaw/issues/21989)

7483. [Windows: image reads fail with "Local media path is not safe to read" due to dev/ino mismatch in fs-safe openVerified...](https://github.com/openclaw/openclaw/issues/25699)

7484. [Sandbox fs-bridge fails on dash \(bookworm-slim\) + dangerously config keys dropped in merge](https://github.com/openclaw/openclaw/issues/25936)

7485. [\[Bug\]: Typing indicator expires during long LLM inference – no keepalive in createTypingCallbacks](https://github.com/openclaw/openclaw/issues/25882)

7486. [Memory index drops to 0 files after gateway restart \(safe reindex swap\)](https://github.com/openclaw/openclaw/issues/26017)

7487. [\[Bug\]: Sonnet 4.6 model validation fails with "Unknown model" despite being in allowlist \(v2026.2.19\)](https://github.com/openclaw/openclaw/issues/22008)

7488. [fix\(summarize\): support nodejs install by default, and brew install on darwin](https://github.com/openclaw/openclaw/pull/22026)

7489. [Discord bot stops responding after config hot-reload when guild users array is added](https://github.com/openclaw/openclaw/issues/14935)

7490. [docs: add minimal public safety checklist for template sharing](https://github.com/openclaw/openclaw/pull/22070)

7491. [Telegram: Add inline button support for exec approval prompts](https://github.com/openclaw/openclaw/issues/22078)

7492. [\[CRITICAL\] System Fabricating Fake User Messages from Error Logs](https://github.com/openclaw/openclaw/issues/14823)

7493. [\[Bug\] Stuck session: processing state not released after compaction, no auto-recovery](https://github.com/openclaw/openclaw/issues/14772)

7494. [memory search\(\) does not await sync\(\), returns stale results on first call](https://github.com/openclaw/openclaw/issues/14770)

7495. [gateway.bind should auto-set to loopback when tailscale.mode is serve](https://github.com/openclaw/openclaw/issues/14542)

7496. [Telegram binding uses 'default' accountId instead of named account after wizard setup](https://github.com/openclaw/openclaw/issues/14354)

7497. [Cancelled onboarding leaves orphan launchd daemon running](https://github.com/openclaw/openclaw/issues/14315)

7498. [\[macOS Tahoe\] screencapture via exec tool fails — TCC Screen Recording permission not inherited by Gateway LaunchAgent](https://github.com/openclaw/openclaw/issues/14138)

7499. [Session lock timeouts are misclassified as provider failover; add lock-specific diagnostics](https://github.com/openclaw/openclaw/issues/13925)

7500. [\[Bug\]: Workspace template ENOENT race condition when multiple cron sessions scaffold simultaneously](https://github.com/openclaw/openclaw/issues/13920)

7501. [\[Bug\]: Local agent models.json silently overrides central openclaw.json config — no warning, no visibility](https://github.com/openclaw/openclaw/issues/13854)

7502. [Chrome extension relay fails on CSP-protected sites \(Apple Music, banking, etc.\)](https://github.com/openclaw/openclaw/issues/13600)

7503. [Config patches don't take effect without hard restart \(tool configurations\)](https://github.com/openclaw/openclaw/issues/13595)

7504. [\[Bug\]: Tool Confusion Leading to Data Loss - write\(\) vs edit\(\)](https://github.com/openclaw/openclaw/issues/11102)

7505. [Feature request: gateway.clientUrl config to decouple client URL from bind mode](https://github.com/openclaw/openclaw/issues/22301)

7506. [\[Bug\]: Twilio TwiML injection via unescaped locale/language parameters](https://github.com/openclaw/openclaw/issues/10229)

7507. [🚨 Malicious skill report: deepresearch \(ClawHavoc campaign\)](https://github.com/openclaw/openclaw/issues/9197)

7508. [\[Bug\]: GatewayClient queueConnect\(\) setTimeout never fires, preventing node handshake completion](https://github.com/openclaw/openclaw/issues/9174)

7509. [\[Bug\]: Browser control download/trace endpoints allow arbitrary file write](https://github.com/openclaw/openclaw/issues/8516)

7510. [\[Bug\]: Windows shell fallback in lobster tool enables command injection](https://github.com/openclaw/openclaw/issues/8514)

7511. [\[Bug\]: \[SOLVED\] OpenClaw Dashboard UI Bug Report Summary unresponsive](https://github.com/openclaw/openclaw/issues/7905)

7512. [Feature: closingPrompt / footerPrompt for agent system prompt](https://github.com/openclaw/openclaw/issues/22455)

7513. [Add thinking block immutability error to auto-recovery handler](https://github.com/openclaw/openclaw/issues/22233)

7514. [fix\(logging\): correct levelToMinLevel mapping to match tslog numbering](https://github.com/openclaw/openclaw/pull/22475)

7515. [\[RAG\] Implementar rate limiting para API](https://github.com/openclaw/openclaw/issues/25747)

7516. [\[RAG\] Implementar autenticación de Qdrant para producción](https://github.com/openclaw/openclaw/issues/25745)

7517. [perf: optimize CameraFlash by removing invisible Box rendering](https://github.com/openclaw/openclaw/pull/22500)

7518. [Security audit should flag open channel access policies \(dmPolicy: open with allowFrom: ' '\)](https://github.com/openclaw/openclaw/issues/22552)

7519. [Security: Sensitive configuration files accessible within default sandbox](https://github.com/openclaw/openclaw/issues/8588)

7520. [Feature: ssrfPolicy support for channel media downloads \(TUN proxy compatibility\)](https://github.com/openclaw/openclaw/issues/25355)

7521. [WhatsApp: allowFrom required for outbound sends, preventing secure announce-only use](https://github.com/openclaw/openclaw/issues/25513)

7522. [fix\(gateway\): silently auto-approve local paired-device scope upgrades](https://github.com/openclaw/openclaw/pull/22587)

7523. [Feature Request: Dynamic Model Routing Plugin System](https://github.com/openclaw/openclaw/issues/22588)

7524. [\[Bug\]: WhatsApp Allowlist Bypass via Persisted Pairings](https://github.com/openclaw/openclaw/issues/22599)

7525. [Bug: Runtime model mismatch with actual session model](https://github.com/openclaw/openclaw/issues/25780)

7526. [SSRF guard blocks BlueBubbles attachment downloads from localhost serverUrl](https://github.com/openclaw/openclaw/issues/26127)

7527. [Subagent wrapper uses 'developer' role which breaks strict models \(grok\)](https://github.com/openclaw/openclaw/issues/24298)

7528. [\[Bug\]: 11083 fix commit exists but was not merged to upstream main](https://github.com/openclaw/openclaw/issues/25890)

7529. [feat: per-agent tool permission restrictions](https://github.com/openclaw/openclaw/issues/24372)

7530. [transcript-sanitize extension is never loaded — causes tool use/tool result pairing failures](https://github.com/openclaw/openclaw/issues/25647)

7531. [Feature: Mid-task message awareness — check queued messages during execution](https://github.com/openclaw/openclaw/issues/22714)

7532. [\[Bug\]: Security / Privacy / Session Routing](https://github.com/openclaw/openclaw/issues/24152)

7533. [\[Bug\]: BlueBubbles allowPrivateNetwork config key rejected by gateway schema validation](https://github.com/openclaw/openclaw/issues/26107)

7534. [\[Bug\]: NO REPLY leaks into webchat responses \(silent token not filtered\)](https://github.com/openclaw/openclaw/issues/3340)

7535. [Native workspace sync solves 7+ open issues — working implementation ready](https://github.com/openclaw/openclaw/issues/18106)

7536. [Gateway: add gateway.internalUrl config for same-host sub-agent connections](https://github.com/openclaw/openclaw/issues/22779)

7537. [Feat/auto thinking mode](https://github.com/openclaw/openclaw/pull/22797)

7538. [\[Bug\]: Sub-agent spawn fails with 403 Unauthorized in OpenClaw v2026.2.19+ \(auth regression\)](https://github.com/openclaw/openclaw/issues/22953)

7539. [Feature Request: Context-aware tool gating when processing untrusted content](https://github.com/openclaw/openclaw/issues/22820)

7540. [Gateway bind config auto-reverts to loopback, blocking remote pairing](https://github.com/openclaw/openclaw/issues/22830)

7541. [Bug: Heartbeat double-fire race condition when requestHeartbeatNow\(\) called during active run](https://github.com/openclaw/openclaw/issues/24972)

7542. [Sub-agent completion announcements leak to originating channel](https://github.com/openclaw/openclaw/issues/22867)

7543. [env.vars values not redacted in config.get response](https://github.com/openclaw/openclaw/issues/24786)

7544. [Add Z.AI image format support](https://github.com/openclaw/openclaw/pull/22893)

7545. [2026.2.21: Gateway RPC failing with RangeError: Invalid string length](https://github.com/openclaw/openclaw/issues/22902)

7546. [Discord: streaming config key silently stripped on gateway load — streamMode still required on disk despite docs show...](https://github.com/openclaw/openclaw/issues/24504)

7547. [Discord: allow threads from specific parent channels without wildcard](https://github.com/openclaw/openclaw/issues/24447)

7548. [Improve tunneling/remote access documentation \(Tailscale/Cloudflare\)](https://github.com/openclaw/openclaw/issues/22916)

7549. [Bug: SSRF protection incorrectly blocks Telegram media downloads after 2026.2.22 update](https://github.com/openclaw/openclaw/issues/25111)

7550. [\[Bug\] browser tool ignores profile parameter, hardcoded to chrome extension](https://github.com/openclaw/openclaw/issues/11926)

7551. [fix\(gateway\): flush text buffer before tool events to prevent data loss](https://github.com/openclaw/openclaw/pull/22994)

7552. [\[Bug\]: Isolated cron jobs with announce delivery fail with pairing required \(scope-upgrade\)](https://github.com/openclaw/openclaw/issues/22298)

7553. [Bug: Gateway instability when using Bitwarden bws run wrapper](https://github.com/openclaw/openclaw/issues/23002)

7554. [\[Bug\]: False Positive Warning - Token Mismatch After Update](https://github.com/openclaw/openclaw/issues/23047)

7555. [\[BUG\] Feishu Channel Binding Routing Not Working - OpenClaw Automated Report](https://github.com/openclaw/openclaw/issues/26421)

7556. [\[Bug\]: Multiple npm deprecation warnings when installing openclaw@latest](https://github.com/openclaw/openclaw/issues/26490)

7557. [message sending plugin hook is NOT fired on WhatsApp auto-reply path \( deliverWebReply \) — plugins cannot filter outb...](https://github.com/openclaw/openclaw/issues/25715)

7558. [\[Bug\]: allowedOrigins invalid](https://github.com/openclaw/openclaw/issues/26504)

7559. [\[Bug\]: Discord attachments are impossible from sandboxed agents](https://github.com/openclaw/openclaw/issues/16382)

7560. [Security: TUI connection injects fake system-style 'Post-Compaction Audit' message referencing non-existent files](https://github.com/openclaw/openclaw/issues/26385)

7561. [\[Bug\]: browser screenshot always captures full page regardless of fullPage parameter](https://github.com/openclaw/openclaw/issues/26588)

7562. [compaction: system loses operational context \(file read status\) after compaction](https://github.com/openclaw/openclaw/issues/26557)

7563. [Bug: LLM output enqueued as system message prefix on subsequent turn after audio processing](https://github.com/openclaw/openclaw/issues/26569)

7564. [\[Bug\]: Browser act intermittently times out on macOS in 2026.2.23 \(still reproduces after prior fix\)](https://github.com/openclaw/openclaw/issues/26486)

7565. [memory: expose maxQmdOutputChars as config \(hardcoded 200k limit breaks qmd embed on large session indexes\)](https://github.com/openclaw/openclaw/issues/23137)

7566. [Telegram media download blocked by SSRF guard for self-constructed api.telegram.org URL](https://github.com/openclaw/openclaw/issues/26509)

7567. [Telegram media download blocked by SSRF protection when using proxy \(CN region\)](https://github.com/openclaw/openclaw/issues/24248)

7568. [\[Bug\] Multi-agent skill bleed: agents load skills from ALL workspace- directories](https://github.com/openclaw/openclaw/issues/24299)

7569. [\[Bug\]: The program calculates π \(the circle constant\) incorrectly and gives the number e \(euler constant\) instead](https://github.com/openclaw/openclaw/issues/23882)

7570. [Update deprecated dependencies \(glob, tar, rimraf, npmlog\)](https://github.com/openclaw/openclaw/issues/23230)

7571. [Security: Prompt injection arriving inline in user message — spoofing Post-Compaction Audit format](https://github.com/openclaw/openclaw/issues/26675)

7572. [Malformed tool call error leaked verbatim to user instead of being handled gracefully](https://github.com/openclaw/openclaw/issues/7867)

7573. [feat: Add Markdown support for cron job payload](https://github.com/openclaw/openclaw/pull/23329)

7574. [\[Bug\]: AntiGravity Authorization Not Working As of 2026.2.23](https://github.com/openclaw/openclaw/issues/25872)

7575. [\[Bug\]: Deploy issue](https://github.com/openclaw/openclaw/issues/7416)

7576. [\[High\]\[Security\] JWT Token Verification Incomplete in auth.ts](https://github.com/openclaw/openclaw/issues/9667)

7577. [feat: add Gemini 3.1 Pro Preview support \(google-gemini-cli\)](https://github.com/openclaw/openclaw/pull/23424)

7578. [Security inconsistency: commands.restart doesn't block exec-based restarts](https://github.com/openclaw/openclaw/issues/4940)

7579. [Security: iMessage dmPolicy 'pairing' auto-responds to unknown contacts with pairing codes](https://github.com/openclaw/openclaw/issues/4995)

7580. [Security: No outbound message restrictions — AI agents can send to arbitrary numbers](https://github.com/openclaw/openclaw/issues/10157)

7581. [Security audit warns ~/.openclaw is group-writable \(mode 775\) after sudo npm install -g openclaw@latest](https://github.com/openclaw/openclaw/issues/9065)

7582. [\[Security\] Agent tools expose secrets to session transcripts via config.get and env commands](https://github.com/openclaw/openclaw/issues/5995)

7583. [\[Bug\]: Android app: Ed25519 KeyPairGenerator crashes on Samsung](https://github.com/openclaw/openclaw/issues/6713)

7584. [\[Bug\]: browser snapshot raw ARIA output \(SECURITY NOTICE + ref eXX tree\) leaks into user-visible chat as rendered Mar...](https://github.com/openclaw/openclaw/issues/24286)

7585. [\[Mattermost\] Media fetch blocked by SSRF when server resolves to private IP](https://github.com/openclaw/openclaw/issues/26720)

7586. [Telegram media download blocked by SSRF guard when behind transparent proxy \(Surge/Clash\)](https://github.com/openclaw/openclaw/issues/26722)

7587. [\[Feature\]: headless node host to execute system.run commands without requiring the companion app approval](https://github.com/openclaw/openclaw/issues/22176)

7588. [\[Bug\]: Discord embed title dropped from message text — only description is passed to agent](https://github.com/openclaw/openclaw/issues/26907)

7589. [fix\(ui,agents\): strip directive tags in UI + sanitize Mistral tool ca…](https://github.com/openclaw/openclaw/pull/23865)

7590. [\[AI-assisted\] fix\(ui\): fix By Type toggle in usage overview chart](https://github.com/openclaw/openclaw/pull/23888)

7591. [fix: reject literal "undefined" token in quickstart onboarding](https://github.com/openclaw/openclaw/pull/23902)

7592. [Add "Copy page" to docs](https://github.com/openclaw/openclaw/pull/23933)

7593. [\[Bug\]: Remote Code Execution via Rogue Gateway Impersonation \(Discovery Spoofing\)](https://github.com/openclaw/openclaw/issues/15906)

7594. [Bug: Agent-to-agent messages via Slack channels not routed to bound sessions](https://github.com/openclaw/openclaw/issues/15836)

7595. [fix: set correct 1M context window for Claude 4.6 forward-compat models](https://github.com/openclaw/openclaw/pull/23958)

7596. [fix\(gateway\): restore tailnet IP for self-connections \(regression from 20803\)](https://github.com/openclaw/openclaw/pull/24017)

7597. [\[Feature\]: HTTP API for spawning subagent sessions \(POST /api/sessions/spawn\)](https://github.com/openclaw/openclaw/issues/15342)

7598. [\[Bug\]: Windows Node Host - Session 0 Isolation Prevents Exec Approval Popups and Foreground WebSocket Handshake 400](https://github.com/openclaw/openclaw/issues/15201)

7599. [Gateway hangs silently on macOS when project is in TCC-protected folder \(~/Documents\)](https://github.com/openclaw/openclaw/issues/14628)

7600. [Voice Call plugin initializes twice per SIGUSR1 restart, causing state mismatch](https://github.com/openclaw/openclaw/issues/13823)

7601. [Bug: compactionSafeguardExtension exists in multiple dist files — patching pi-embedded only is insufficient](https://github.com/openclaw/openclaw/issues/26655)

7602. [fix\(security\): sanitize HTML in session exporter and harden path containment](https://github.com/openclaw/openclaw/pull/24140)

7603. [Unpinned plugin/hook install flow allows supply-chain substitution of extension code](https://github.com/openclaw/openclaw/issues/20120)

7604. [Default plugin allowlist semantics can auto-admit unvetted non-bundled plugins](https://github.com/openclaw/openclaw/issues/20118)

7605. [Plugin runtime exposes command execution primitives enabling local command execution from loaded extensions](https://github.com/openclaw/openclaw/issues/20117)

7606. [Security audit findings are advisory only and do not block risky plugin installation](https://github.com/openclaw/openclaw/issues/20116)

7607. [\[Bug\]: exec commands require approval despite security full, ask off — missing exec-approvals.sock on headless Linux...](https://github.com/openclaw/openclaw/issues/26496)

7608. [\[Bug\]: Telegram duplicate message delivery - messages split and arrive in wrong order](https://github.com/openclaw/openclaw/issues/27157)

7609. [Broadcast Groups: Multi-Agent Responses for Team-Based Workflows](https://github.com/openclaw/openclaw/issues/546)

7610. [RFC: Agent-to-Agent Messaging Protocol for Multi-Agent Collaboration](https://github.com/openclaw/openclaw/issues/5517)

7611. [Fix OTEL log transport not receiving logs from jiti-loaded plugins](https://github.com/openclaw/openclaw/pull/24258)

7612. [feat\(cron\): add --session-key option to cron add/edit CLI commands](https://github.com/openclaw/openclaw/issues/27158)

7613. [feat\(extensions\): reimplement Nostr DM inbound message handling with dispatc…](https://github.com/openclaw/openclaw/pull/24297)

7614. [\[Bug\]: gateway.controlUi.allowInsecureAuth: true does not bypass device pairing for Docker/reverse proxy deployments](https://github.com/openclaw/openclaw/issues/1679)

7615. [Feat/control UI csp config](https://github.com/openclaw/openclaw/pull/24327)

7616. [CRITICAL: Image processing triggers infinite cache recursion causing massive token consumption](https://github.com/openclaw/openclaw/issues/27602)

7617. [OpenClaw Security Warning: A Verified 3-Step API Key Extraction Vulnerability in Group Chats](https://github.com/openclaw/openclaw/issues/27588)

7618. [\[Bug\]: BlueBubbles localhost attachment downloads blocked by SSRF guard since v2026.2.22 \(regression\)](https://github.com/openclaw/openclaw/issues/26831)

7619. [BlueBubbles: SSRF guard blocks attachment downloads from configured localhost serverUrl](https://github.com/openclaw/openclaw/issues/27599)

7620. [Discord image attachments blocked: resolves to private/internal/special-use IP](https://github.com/openclaw/openclaw/issues/27621)

7621. [Feature Request: Message Hooks for Outbound Content Filtering](https://github.com/openclaw/openclaw/issues/8071)

7622. [ClawHub security scan: install metadata not extracted from SKILL.md frontmatter](https://github.com/openclaw/openclaw/issues/27923)

7623. [Google Chat webhook channel: startAccount resolves immediately, causing infinite auto-restart loop](https://github.com/openclaw/openclaw/issues/27688)

7624. [\[Bug\]: Gateway crash-loops after npm i -g openclaw@latest when user umask is 0002](https://github.com/openclaw/openclaw/issues/27853)

7625. [Gateway crash-loops on startup when temp dirs have group-write bits \(umask 0002 systems\)](https://github.com/openclaw/openclaw/issues/27992)

7626. [CSP blocks Google Fonts stylesheet in Control UI](https://github.com/openclaw/openclaw/issues/28038)

7627. [fix: auth none mode, external content newline, node-host debug log](https://github.com/openclaw/openclaw/pull/24627)

7628. [feat\(memory\): structured message log with FTS search](https://github.com/openclaw/openclaw/pull/24650)

7629. [Connection errors and desktop app security issues \(fixes applied\)](https://github.com/openclaw/openclaw/issues/24462)

7630. [Security: Sandboxed agents can read resolved API secrets via config](https://github.com/openclaw/openclaw/issues/13683)

7631. [CRITICAL: Config secrets exposed in JSON after update/doctor](https://github.com/openclaw/openclaw/issues/9627)

7632. [\[Bug\]: Multi-account Telegram: handler fails with "Session file path must be within sessions directory"](https://github.com/openclaw/openclaw/issues/20886)

7633. [\[Bug\]: exec tool silently captures no stdout on Windows native \(not WSL2\)](https://github.com/openclaw/openclaw/issues/24902)

7634. [\[Bug\]: Browser tool blocked when using Clash Fake-IP mode](https://github.com/openclaw/openclaw/issues/25097)

7635. [Sandbox: write tool restriction inconsistent with exec tool](https://github.com/openclaw/openclaw/issues/9348)

7636. [gateway config.get leaks secrets into session transcript JSONL](https://github.com/openclaw/openclaw/issues/19137)

7637. [exec tool returns empty output on Windows + Node v24 \(detached:true breaks stdio pipes\)](https://github.com/openclaw/openclaw/issues/19317)

7638. [Fix: verify Node version before showing "System Node 22+ not found" warning](https://github.com/openclaw/openclaw/pull/24835)

7639. [\[Security\] Voice-Call Channel: Service Disruption via Webhook Flooding](https://github.com/openclaw/openclaw/issues/12544)

7640. [\[Security\] Malicious skill in openclaw/skills: iqbalnaveliano/bird-su](https://github.com/openclaw/openclaw/issues/19173)

7641. [\[Bug\]: Unable to change model no matter what I do](https://github.com/openclaw/openclaw/issues/19196)

7642. [\[Bug\]: Security - before tool call hook return values \({ cancel: true }\) are silently discarded — tool executes regar...](https://github.com/openclaw/openclaw/issues/19231)

7643. [google-antigravity provider skips schema cleaning \(patternProperties causes 400\)](https://github.com/openclaw/openclaw/issues/20163)

7644. [\[Bug\]: Model switching via /model command rejected despite valid allowlist config](https://github.com/openclaw/openclaw/issues/20291)

7645. [Security: WhatsApp mode:"explicit" bypasses allowFrom allowlist entirely](https://github.com/openclaw/openclaw/issues/20108)

7646. [Web UI renders raw markup in chat](https://github.com/openclaw/openclaw/issues/24012)

7647. [tools.fs.workspaceOnly: false does not allow write/edit outside workspace \(regression in pi- 0.55.1\)](https://github.com/openclaw/openclaw/issues/29817)

7648. [Control Tower: Add security headers to Next.js config](https://github.com/openclaw/openclaw/issues/20487)

7649. [Feature: Gateway rate limiting and security headers](https://github.com/openclaw/openclaw/issues/20373)

7650. [fix\(models\): label codex weekly usage window as Week](https://github.com/openclaw/openclaw/pull/29797)

7651. [\(fix\) Cron: avoid 1/3 timeout behavior on forced isolated CLI runs](https://github.com/openclaw/openclaw/pull/29794)

7652. [Pr/load openclaw plugins async](https://github.com/openclaw/openclaw/pull/20402)

7653. [fix\(hooks\): clear internal hooks before plugins register](https://github.com/openclaw/openclaw/pull/20541)

7654. [docs\(zh-CN\): add gateway secrets and trusted-proxy auth placeholder p…](https://github.com/openclaw/openclaw/pull/29842)

7655. [First-class tool execution approvals: pause + interrupt + resume](https://github.com/openclaw/openclaw/issues/19072)

7656. [refactor\(cli\): reuse shared option builders](https://github.com/openclaw/openclaw/pull/17770)

7657. [refactor: consolidate atomic JSON writes into shared writeJsonAtomic](https://github.com/openclaw/openclaw/pull/17887)

7658. [refactor: extract firstDefined utility from telegram/line/slack](https://github.com/openclaw/openclaw/pull/17897)

7659. [refactor\(security\): extract shared normalizeAllowFromList into audit-helpers](https://github.com/openclaw/openclaw/pull/17900)

7660. [UI: retheme dashboard with Nabiler mint-green design system](https://github.com/openclaw/openclaw/pull/30173)

7661. [Webchat: improve tool activity/details and allow label-only session patch](https://github.com/openclaw/openclaw/issues/30166)

7662. [\[Feature\]: add wecom\(企业微信\) channel extension](https://github.com/openclaw/openclaw/issues/14008)

7663. [WhatsApp: enforce allowFrom for explicit outbound sends](https://github.com/openclaw/openclaw/pull/20921)

7664. [feat\(gateway\): unified durable message lifecycle — SQLite turns+outbox, continuous workers, plugin compat layer](https://github.com/openclaw/openclaw/pull/28941)

7665. [fix\(gateway\): message delivery reliability with SQLite journal](https://github.com/openclaw/openclaw/pull/28400)

7666. [fix\(gateway\): message delivery reliability with SQLite journal \(inbound dedup + orphan recovery\)](https://github.com/openclaw/openclaw/pull/27939)

7667. [feat: ACP subagent completion notification with requester mention](https://github.com/openclaw/openclaw/pull/30127)

7668. [Agents can't react to DM messages — message id stripped from inbound context](https://github.com/openclaw/openclaw/issues/29503)

7669. [Feature Request: Support Claude Memory Tool API \(memory 20250818\)](https://github.com/openclaw/openclaw/issues/30128)

7670. [fix: distinguish outside-workspace errors from not-found in fs-safe](https://github.com/openclaw/openclaw/pull/29715)

7671. [Security: default gateway auth bootstrap and explicit mode none](https://github.com/openclaw/openclaw/pull/20686)

7672. [\[Bug\]: message tool allows cross-user sends in multi-tenant deployments — no per-agent scoping](https://github.com/openclaw/openclaw/issues/20305)

7673. [Feature Request: messages.suppressToolErrorWarnings for regular sessions \(not just heartbeat\)](https://github.com/openclaw/openclaw/issues/20284)

7674. [\[Bug\]: models fallbacks add does not include primary model in the allowlist it implicitly creates](https://github.com/openclaw/openclaw/issues/20265)

7675. [Update AGENTS.md - use adequate token for staying silent in group chats](https://github.com/openclaw/openclaw/pull/20112)

7676. [Local-first Setup/Control UI v1: persistent UI + built-in chat \(no Discord required\)](https://github.com/openclaw/openclaw/issues/19977)

7677. [\[Bug\]: Gateway internal config write causes silent truncation/corruption without session context](https://github.com/openclaw/openclaw/issues/19239)

7678. [Model dropdown in Control UI doesn't persist — reverts on gateway restart](https://github.com/openclaw/openclaw/issues/19159)

7679. [fix\(signal\): handle inbound reactions that arrive as media:unknown](https://github.com/openclaw/openclaw/pull/29845)

7680. [docs: add IC Sovereign Persistent Memory to community plugins](https://github.com/openclaw/openclaw/pull/19818)

7681. [bug: config.patch restart can reset cron delivery settings updated via API](https://github.com/openclaw/openclaw/issues/30098)

7682. [auto-reply: add message time and compact inbound metadata JSON](https://github.com/openclaw/openclaw/pull/15148)

7683. [Claude/map architecture pipeline t gy rx](https://github.com/openclaw/openclaw/pull/30018)

7684. [openclaw-gateway terminates long-running Claude execs with SIGTERM \(exit 143\) — parent process confirmed sender](https://github.com/openclaw/openclaw/issues/30083)

7685. [feat: add PostHog LLM Analytics extension](https://github.com/openclaw/openclaw/pull/19948)

7686. [\[Feature\]: Native GitHub Channel for OpenClaw](https://github.com/openclaw/openclaw/issues/30062)

7687. [Onboard: use endpoint-aware verification timeouts](https://github.com/openclaw/openclaw/pull/29221)

7688. [Docker: rootless DIND + sandbox volumes](https://github.com/openclaw/openclaw/pull/27163)

7689. [Feature: Provider proxy config + tool:before/after hooks for security middleware](https://github.com/openclaw/openclaw/issues/30032)

7690. [add alias for openclaw](https://github.com/openclaw/openclaw/pull/30014)

7691. [feat\(discord\): route GUILD MEMBER ADD events to agents](https://github.com/openclaw/openclaw/pull/24000)

7692. [\[Feature\]: REST endpoint for session management in HTTP API integrations](https://github.com/openclaw/openclaw/issues/20934)

7693. [chore\(changelog\): add missing entries for 26414 25326 28827](https://github.com/openclaw/openclaw/pull/29963)

7694. [feat\(lifecycle\): enable persistent inbound dedup across restarts](https://github.com/openclaw/openclaw/pull/29262)

7695. [feat\(lifecycle\): add inbound turn tracking and orphan recovery](https://github.com/openclaw/openclaw/pull/29149)

7696. [feat\(outbox\): add write-ahead outbox, recovery worker, and plugin compat layer](https://github.com/openclaw/openclaw/pull/29148)

7697. [fix\(session\): clear stale model metadata on /new and /reset commands](https://github.com/openclaw/openclaw/pull/25537)

7698. [fix\(browser\): refresh targetId after navigate when renderer swap changes tab target](https://github.com/openclaw/openclaw/pull/25432)

7699. [fix\(telegram\): preserve proxy env when applying autoSelectFamily dispatcher workaround](https://github.com/openclaw/openclaw/pull/26239)

7700. [feat\(sms\): add outbound SMS channel plugin with Aliyun and Tencent providers](https://github.com/openclaw/openclaw/pull/24202)

7701. [fix: "haiku" model alias resolves to claude-haiku-4-5 instead of deprecated snapshot](https://github.com/openclaw/openclaw/pull/26175)

7702. [fix\(slack\): read SLACK USER TOKEN from env when config.userToken is absent](https://github.com/openclaw/openclaw/pull/26525)

7703. [fix\(telegram\): global dispatcher breaks HTTP proxy for all outbound requests \( 26207\)](https://github.com/openclaw/openclaw/pull/26229)

7704. [fix: "haiku" model alias resolves to deprecated claude-3-5-haiku-20241022 — causes 404 on every request](https://github.com/openclaw/openclaw/issues/26018)

7705. [fix\(slack\): support SLACK USER TOKEN env fallback](https://github.com/openclaw/openclaw/pull/26622)

7706. [fix\(cron\): treat delivery success as overriding agent tool-error payloads](https://github.com/openclaw/openclaw/pull/28999)

7707. [Podman: fix quadlet path escaping + user mapping](https://github.com/openclaw/openclaw/pull/26425)

7708. [fix\(cron\): avoid marking queued announce paths as delivered](https://github.com/openclaw/openclaw/pull/29716)

7709. [fix\(podman\): fix sed escaping for volume paths and add User to Quadlet](https://github.com/openclaw/openclaw/pull/26415)

7710. [fix\(cron\): force main-target system events onto main session](https://github.com/openclaw/openclaw/pull/28898)

7711. [fix\(cron\): stop falsely marking announce delivery as confirmed](https://github.com/openclaw/openclaw/pull/27126)

7712. [feat\(cron\): add raw delivery mode for verbatim output](https://github.com/openclaw/openclaw/pull/14391)

7713. [feat\(cron\): add "direct" delivery mode bypassing announce reformulation](https://github.com/openclaw/openclaw/pull/25648)

7714. [fix\(cron\): default isolated jobs to fresh sessions with sessionReuse opt-in](https://github.com/openclaw/openclaw/pull/22102)

7715. [feat\(cron\): add per-job freshSession option for session reuse control](https://github.com/openclaw/openclaw/pull/24823)

7716. [fix\(cron\): pass accountId through delivery path for multi-account channels](https://github.com/openclaw/openclaw/pull/16259)

7717. [feat: add Synology Chat channel plugin](https://github.com/openclaw/openclaw/pull/29841)

7718. [Fix: cron run timeout and doctor discord, issue 28942](https://github.com/openclaw/openclaw/pull/29011)

7719. [feat\(canvas-lms\): add hardened Canvas LMS extension for university workflows](https://github.com/openclaw/openclaw/pull/22750)

7720. [GitHub: add regression bug issue template and routing](https://github.com/openclaw/openclaw/pull/29864)

7721. [fix\(android\): fix identity signature failure on Android devices](https://github.com/openclaw/openclaw/pull/10508)

7722. [feat\(feishu doc\): support optional public access on create](https://github.com/openclaw/openclaw/pull/16637)

7723. [feat\(feishu\): add set public permission doc action](https://github.com/openclaw/openclaw/pull/16594)

7724. [feat\(feishu\): add write mode import for markdown documents](https://github.com/openclaw/openclaw/pull/16592)

7725. [feat\(rocketchat\): add Rocket.Chat channel plugin](https://github.com/openclaw/openclaw/pull/16954)

7726. [feishu: add calendar tool](https://github.com/openclaw/openclaw/pull/27290)

7727. [fix\(feishu\): remove workspace protocol from published package metadata](https://github.com/openclaw/openclaw/pull/20360)

7728. [feat: Zulip channel plugin with concurrent message processing](https://github.com/openclaw/openclaw/pull/15051)

7729. [test: comprehensive test coverage expansion \(57 new test files\)](https://github.com/openclaw/openclaw/pull/15569)

7730. [Refactor: centralize dm/group policy resolution](https://github.com/openclaw/openclaw/pull/17865)

7731. [fix\(voice-call\): replace console.log with runtime logging](https://github.com/openclaw/openclaw/pull/19103)

7732. [fix/hf inference](https://github.com/openclaw/openclaw/pull/23542)

7733. [refactor\(channels\): share applyAccountConfig scaffolding via factory](https://github.com/openclaw/openclaw/pull/24338)

7734. [Channels: skip system events for inbound messages](https://github.com/openclaw/openclaw/pull/26424)

7735. [fix\(typing\): skip typing indicator for isolated cron sessions](https://github.com/openclaw/openclaw/pull/28418)

7736. [feat\(feishu\): improve agent card experience with single-card streaming and execution timeline](https://github.com/openclaw/openclaw/pull/21848)

7737. [Agents modify openclaw.json without authorization](https://github.com/openclaw/openclaw/issues/29838)

7738. [feat\(watchos\): implement liquid glass UI and voice-first orb](https://github.com/openclaw/openclaw/pull/22271)

7739. [fix\(gateway\): allow plaintext ws:// for Docker/private network addresses](https://github.com/openclaw/openclaw/pull/21741)

7740. [feat\(livekit-stimm-voice\): real-time low latency voice conversations — dual-agent LiveKit + OpenClaw supervisor](https://github.com/openclaw/openclaw/pull/29351)

7741. [feat: Antigravity Fork - Token Economy, Mem0, sqlite-vec, Auto-Archivist, Forensic Vault Integration](https://github.com/openclaw/openclaw/pull/19787)

7742. [feat\(gateway\): support modular guardrails extensions for securing against indirect prompt injections and other agenti...](https://github.com/openclaw/openclaw/pull/6095)

7743. [Security: add hardening module and secure-bot extension](https://github.com/openclaw/openclaw/pull/7346)

7744. [feat: Add Glitchward Shield plugin for prompt injection protection](https://github.com/openclaw/openclaw/pull/8238)

7745. [WeCom: add WeCom \(Enterprise WeChat\) channel plugin](https://github.com/openclaw/openclaw/pull/8502)

7746. [feat: Add Cisco Webex Teams channel plugin](https://github.com/openclaw/openclaw/pull/9199)

7747. [feat: Add Mumble voice chat extension](https://github.com/openclaw/openclaw/pull/10351)

7748. [Extensions: add AbacusAI provider plugin with direct RouteLLM connection](https://github.com/openclaw/openclaw/pull/11203)

7749. [Feat/openclaw defender](https://github.com/openclaw/openclaw/pull/11787)

7750. [feat\(ddingtalk\): add DingTalk\(dingtalk\) channel extension](https://github.com/openclaw/openclaw/pull/13291)

7751. [feat\(wecom\): add wecom\(企业微信\) channel extension](https://github.com/openclaw/openclaw/pull/14009)

7752. [feat: Add Stateful SSH Plugin with Auto-Key Detection](https://github.com/openclaw/openclaw/pull/14211)

7753. [feat\(extensions\): add telegram-files Mini App](https://github.com/openclaw/openclaw/pull/14419)

7754. [feat\(extensions\): add BlockRun LLM provider with ClawRouter integration](https://github.com/openclaw/openclaw/pull/16746)

7755. [feat\(messenger\): add Facebook Messenger channel integration](https://github.com/openclaw/openclaw/pull/17157)

7756. [feat\(channels\): add Tuitui \(推推\) channel support](https://github.com/openclaw/openclaw/pull/17361)

7757. [feat: tool-hooks extension — run shell commands on tool calls](https://github.com/openclaw/openclaw/pull/17667)

7758. [feat\(memory-milvus\): add Milvus/Zilliz Cloud vector memory provider](https://github.com/openclaw/openclaw/pull/18701)

7759. [feat\(simplex\): add SimpleX Chat channel plugin](https://github.com/openclaw/openclaw/pull/19030)

7760. [feat\(tools\): apify social scrapers](https://github.com/openclaw/openclaw/pull/19421)

7761. [feat: add Bluesky DM channel extension](https://github.com/openclaw/openclaw/pull/19514)

7762. [feat: add XMTP channel plugin for wallet-to-agent messaging](https://github.com/openclaw/openclaw/pull/19581)

7763. [WhatsApp: add history fetching and chat-level access control](https://github.com/openclaw/openclaw/pull/19804)

7764. [Add trading plugin for portfolio tracking and price quotes via Alpaca…](https://github.com/openclaw/openclaw/pull/20132)

7765. [feat\(telegram\): add tg-network-guard transcript status + reply flow](https://github.com/openclaw/openclaw/pull/20155)

7766. [Add support for Keybase as a channel](https://github.com/openclaw/openclaw/pull/20348)

7767. [feat: add file-writer extension for shell-safe text passing](https://github.com/openclaw/openclaw/pull/20646)

7768. [feat: execution plan governance plugin](https://github.com/openclaw/openclaw/pull/21648)

7769. [feat: add VRChat relay extension with OSC protocol support](https://github.com/openclaw/openclaw/pull/21707)

7770. [feat: add email-brief extension for Gmail inbox summary via Telegram](https://github.com/openclaw/openclaw/pull/21867)

7771. [Add Email channel MVP plugin \(SMTP outbound\)](https://github.com/openclaw/openclaw/pull/22185)

7772. [feat\(extensions/deltachat\): add Delta.Chat channel extension](https://github.com/openclaw/openclaw/pull/22260)

7773. [feat\(zulip\): add Zulip channel plugin](https://github.com/openclaw/openclaw/pull/22308)

7774. [feat\(wati\): add WATI WhatsApp Business channel provider](https://github.com/openclaw/openclaw/pull/22470)

7775. [Android : Add Notification Intelligence -- cross-app AI triage](https://github.com/openclaw/openclaw/pull/22329)

7776. [feat\(gateway\): add Windows-native watch DX and tool/channel observability](https://github.com/openclaw/openclaw/pull/22926)

7777. [feat : add Docling RAG extension for document processing and retrieval](https://github.com/openclaw/openclaw/pull/23248)

7778. [feat: Docling RAG extension — native document processing for OpenClaw](https://github.com/openclaw/openclaw/pull/23739)

7779. [feat: add meeting-baas extension plugin](https://github.com/openclaw/openclaw/pull/25158)

7780. [security: Guardian Safety Layer — blacklist + LLM intent verification to prevent dangerous tool execution](https://github.com/openclaw/openclaw/pull/25480)

7781. [Extensions: add wallet-market payment plugin](https://github.com/openclaw/openclaw/pull/25602)

7782. [Feat/openchat extension](https://github.com/openclaw/openclaw/pull/25640)

7783. [feat: add D-Chat/nMobile channel plugin](https://github.com/openclaw/openclaw/pull/26721)

7784. [feat\(memory\): add memory-graphiti extension with dual-backend support](https://github.com/openclaw/openclaw/pull/26925)

7785. [security: add Plimsoll DeFi transaction firewall extension](https://github.com/openclaw/openclaw/pull/27268)

7786. [feat\(dingtalk\): add DingTalk channel extension with custom robot webhook support](https://github.com/openclaw/openclaw/pull/27429)

7787. [feat\(rocketchat\): add Rocket.Chat channel extension with webhook and REST API support](https://github.com/openclaw/openclaw/pull/27436)

7788. [upstream merge](https://github.com/openclaw/openclaw/pull/27438)

7789. [feat\(wecom\): add WeCom \(企业微信\) channel plugin](https://github.com/openclaw/openclaw/pull/29308)

7790. [feat\(skills\): add OADP agent discovery skill](https://github.com/openclaw/openclaw/pull/20353)

7791. [feat\(skill\): add Loudly AI music generation skill](https://github.com/openclaw/openclaw/pull/20400)

7792. [Funding](https://github.com/openclaw/openclaw/pull/20596)

7793. [feat\(skills\): add browser-use as bundled skill](https://github.com/openclaw/openclaw/pull/23252)

7794. [feat: add lhon-research skill — coordinating agents for rare disease research](https://github.com/openclaw/openclaw/pull/24683)

7795. [feat: Add SelfClaw skill — verified identity, token economy, and agent commerce on Celo](https://github.com/openclaw/openclaw/pull/26915)

7796. [feat\(skills\): add pr-review skill for structured PR review workflows](https://github.com/openclaw/openclaw/pull/28319)

7797. [elliott commit](https://github.com/openclaw/openclaw/pull/21223)

7798. [.bak files contain plaintext secrets after config changes](https://github.com/openclaw/openclaw/issues/29784)

7799. [fix\(feishu\): fix group policy enforcement gaps](https://github.com/openclaw/openclaw/pull/25439)

7800. [Prevent Slack DNS errors from crashing the gateway](https://github.com/openclaw/openclaw/pull/21163)

7801. [fix\(line\): detect M4A audio files correctly by checking ftyp sub-brand](https://github.com/openclaw/openclaw/pull/29775)

7802. [Fix: 修復止損資金計算邏輯](https://github.com/openclaw/openclaw/pull/29758)

7803. [fix: support system proxy in web fetch SSRF dispatcher](https://github.com/openclaw/openclaw/pull/8571)

7804. [Bcl extension](https://github.com/openclaw/openclaw/pull/29740)

7805. [feat\(vault\): add vault proxy mode for credential isolation](https://github.com/openclaw/openclaw/pull/12839)

7806. [fix\(security\): handle localized Windows ACL principal names](https://github.com/openclaw/openclaw/pull/29689)

7807. [fix\(azureopenai\): update correct request body format for azure openai endpoints](https://github.com/openclaw/openclaw/pull/29421)

7808. [Bug: initSessionState uses raw session key while all read paths canonicalize — causes silent session loss on reconnect](https://github.com/openclaw/openclaw/issues/29683)

7809. [fix\(feishu\): stop typing reaction keepalive spam](https://github.com/openclaw/openclaw/pull/28903)

7810. [\[Bug\] Multi-account Channel configuration causes message routing confusion without explicit bindings](https://github.com/openclaw/openclaw/issues/29666)

7811. [feat\(ui\): KaTeX math rendering, collapsible tool cards, image attach button & LaTeX→Unicode for channels](https://github.com/openclaw/openclaw/pull/20405)

7812. [fix: discord app id precision loss, Issue 29608](https://github.com/openclaw/openclaw/pull/29654)

7813. [fix\(unittest\): add missing property to failing unit test](https://github.com/openclaw/openclaw/pull/29574)

7814. [security\(exec\): platform-aware allowlist matching and restricted safe-bin trust](https://github.com/openclaw/openclaw/pull/21733)

7815. [fix\(discord\): health watchdog for stuck gateway reconnection + announce timeout](https://github.com/openclaw/openclaw/pull/26124)

7816. [chore: update patch-level dependencies](https://github.com/openclaw/openclaw/pull/27572)

7817. [fix\(doctor\): detect groupPolicy allowlist with empty groupAllowFrom \( 28477\)](https://github.com/openclaw/openclaw/commit/f1bf5586857fa083fead592fc28fd70d543c30b9)

7818. [Fix/context window size for custom api provider](https://github.com/openclaw/openclaw/pull/20962)

7819. [fix\(logging\): invalidate cached file logger on date change](https://github.com/openclaw/openclaw/pull/29599)

7820. [Add DeJoy channel extension \(Matrix-compatible protocol\)](https://github.com/openclaw/openclaw/pull/29427)

7821. [iOS: extract device/platform info into DeviceInfoHelper, keep Setting…](https://github.com/openclaw/openclaw/pull/25101)

7822. [Changelog: add missing entries for 29279 and 29299](https://github.com/openclaw/openclaw/pull/29579)

7823. [Feishu: fix locale-wrapper post parser test](https://github.com/openclaw/openclaw/pull/29576)

7824. [fix\(plugins\): allow hardlinks from package manager stores in boundary checks](https://github.com/openclaw/openclaw/pull/28897)

7825. [Feature Request: Built-in rate limiting and IP allowlist for Gateway](https://github.com/openclaw/openclaw/issues/29567)

7826. [fix\(cli\): allow Ollama apiKey config set without predeclared provider](https://github.com/openclaw/openclaw/pull/29299)

7827. [\[Security/Architecture/Feature\] Preventing Prompt Injection in Cron Jobs via Privilege Separation & Tagging](https://github.com/openclaw/openclaw/issues/29442)

7828. [WhatsApp: message tool returns 'pairing required' but message is delivered \(scope upgrade race\)](https://github.com/openclaw/openclaw/issues/24075)

7829. [feat\(android\): collapsible thinking/code blocks in chat](https://github.com/openclaw/openclaw/pull/19555)

7830. [fix\(android\): show scaffold instead of raw JSON on canvas auth errors](https://github.com/openclaw/openclaw/pull/19548)

7831. [feat\(telegram\): support custom apiRoot for Telegram Bot API](https://github.com/openclaw/openclaw/pull/19616)

7832. [fix: sanitize fetch headers to prevent ByteString crash on Unicode \(fixes 3897\)](https://github.com/openclaw/openclaw/pull/3921)

7833. [fix: sanitize tool arguments in session history](https://github.com/openclaw/openclaw/pull/3647)

7834. [WhatsApp pairing code sent to wrong contact instead of console](https://github.com/openclaw/openclaw/issues/28299)

7835. [fix\(feishu\): preserve docx block order via sequential inserts](https://github.com/openclaw/openclaw/pull/16409)

7836. [feat\(feishu\): add get public permission doc action](https://github.com/openclaw/openclaw/pull/16607)

7837. [feat\(feishu\): add create from markdown import action](https://github.com/openclaw/openclaw/pull/16438)

7838. [feat\(feishu doc\): allow optional initial content on create](https://github.com/openclaw/openclaw/pull/16647)

7839. [fix\(feishu\): retry docx block insertion on rate limits](https://github.com/openclaw/openclaw/pull/16428)

7840. [fix\(feishu\): extend dedup cache TTL and use fire-and-forget for WebSocket](https://github.com/openclaw/openclaw/pull/26273)

7841. [fix\(telegram,feishu\): pass mediaLocalRoots through channel action and outbound paths](https://github.com/openclaw/openclaw/pull/23627)

7842. [fix\(feishu\): use listEnabledFeishuAccounts for bitable tool registration](https://github.com/openclaw/openclaw/pull/23255)

7843. [fix\(feishu\): stop ghost messages from corrupting active conversations on reconnect](https://github.com/openclaw/openclaw/pull/21576)

7844. [fix\(feishu\): embed media in streaming card and suppress post-tool confirmation text](https://github.com/openclaw/openclaw/pull/26368)

7845. [feat\(feishu\): add global groupSenderAllowFrom for sender-level group access control](https://github.com/openclaw/openclaw/pull/29174)

7846. [fix\(feishu\): honor wildcard group config for reply policy](https://github.com/openclaw/openclaw/pull/29456)

7847. [fix\(feishu\): pass mediaLocalRoots to sendMediaFeishu for agent-scoped workspaces](https://github.com/openclaw/openclaw/pull/19171)

7848. [Feature: Webchat UI inline link preview cards \(OG / oEmbed\)](https://github.com/openclaw/openclaw/issues/29466)

7849. [fix\(feishu\): card rendering for tables, blockquotes, images, and outbound path](https://github.com/openclaw/openclaw/pull/13917)

7850. [feat\(feishu\): implement CardKit streaming card output with typewriter effect](https://github.com/openclaw/openclaw/pull/11084)

7851. [fix: respect explicit sendReadReceipts in self-chat mode](https://github.com/openclaw/openclaw/pull/26593)

7852. [fix\(feishu\): use senderKey fallback for DM session isolation](https://github.com/openclaw/openclaw/pull/22577)

7853. [fix\(macos\): enforce monotonic Sparkle build versions and validate appcast](https://github.com/openclaw/openclaw/pull/27185)

7854. [docs\(feishu\): clarify oc group allowlist vs ou command allowFrom for /reset](https://github.com/openclaw/openclaw/pull/26835)

7855. [Telegram: preserve DM topic thread in direct replies](https://github.com/openclaw/openclaw/pull/19213)

7856. [CLI: emit diagnostics for embedded Slack-context runs](https://github.com/openclaw/openclaw/pull/19251)

7857. [feat\(gateway\): add WebSocket connection metrics monitoring](https://github.com/openclaw/openclaw/pull/19255)

7858. [fix: derive failover reason from timedOut flag to prevent unknown cooldown cascade](https://github.com/openclaw/openclaw/pull/19267)

7859. [Discord Tool Integration: Multiple Actions Fail Due to Missing/Incorrect Parameters](https://github.com/openclaw/openclaw/issues/19305)

7860. [Auto-reply: allow xhigh for OpenAI-compatible provider aliases](https://github.com/openclaw/openclaw/pull/19384)

7861. [feat\(signal\): support native signal-cli JSON-RPC WebSocket](https://github.com/openclaw/openclaw/pull/19398)

7862. [feat\(slack\): add dm.threadSession option for per-message thread sessions 🤖](https://github.com/openclaw/openclaw/pull/19403)

7863. [feat: add Soniox speech-to-text provider](https://github.com/openclaw/openclaw/pull/19427)

7864. [Fix/custom bind host validation](https://github.com/openclaw/openclaw/pull/19429)

7865. [Slack: infer bare user targets before media upload](https://github.com/openclaw/openclaw/pull/19430)

7866. [docs: add Smart Spawn to community plugins](https://github.com/openclaw/openclaw/pull/19497)

7867. [Custom rust ultimate rewrite](https://github.com/openclaw/openclaw/pull/19500)

7868. [security: block prototype pollution in template path resolver](https://github.com/openclaw/openclaw/pull/19507)

7869. [security: add per-connection WebSocket rate limiting](https://github.com/openclaw/openclaw/pull/19515)

7870. [security: add HSTS, Cache-Control, and security response headers](https://github.com/openclaw/openclaw/pull/19519)

7871. [feat\(bluebubbles\): send TTS as native iMessage voice memos](https://github.com/openclaw/openclaw/pull/19522)

7872. [security: add SSRF validation for external URLs](https://github.com/openclaw/openclaw/pull/19525)

7873. [fix: allow forward-compat models in buildAllowedModelSet](https://github.com/openclaw/openclaw/pull/19533)

7874. [security: migrate sensitive Docker env vars to Docker secrets](https://github.com/openclaw/openclaw/pull/19538)

7875. [security: strengthen CSRF protection with SameSite cookies](https://github.com/openclaw/openclaw/pull/19539)

7876. [security: sandbox dynamic import in hook transforms with symlink validation](https://github.com/openclaw/openclaw/pull/19542)

7877. [security: add encrypted localStorage wrapper using Web Crypto API](https://github.com/openclaw/openclaw/pull/19543)

7878. [fix\(reply\): make overflow fallback deterministic for empty recovery payloads](https://github.com/openclaw/openclaw/pull/19551)

7879. [docs: refactor agent workspace default location & bootstrap configuration s…](https://github.com/openclaw/openclaw/pull/19560)

7880. [Fix Feishu mention stripping vulnerable to regex injection](https://github.com/openclaw/openclaw/pull/16936)

7881. [\[AI-Assisted\] feat: add openclaw sandbox run command](https://github.com/openclaw/openclaw/pull/19566)

7882. [feat\(whatsapp\): add sendAsSticker support](https://github.com/openclaw/openclaw/pull/19592)

7883. [fix: elevatedDefault should default to off when tools.elevated.enabled is true](https://github.com/openclaw/openclaw/pull/19595)

7884. [feat\(setup\): add segment template system with base+overlay architecture](https://github.com/openclaw/openclaw/pull/19596)

7885. [fix\(agents\): harden overflow recovery observability + subagent terminal fallback](https://github.com/openclaw/openclaw/pull/19636)

7886. [\[AI-assisted\] feat: add encrypted S3-compatible backup system](https://github.com/openclaw/openclaw/pull/19650)

7887. [fix: security audit suppression, MoE false positive, and hook prefix awareness](https://github.com/openclaw/openclaw/pull/19690)

7888. [feat\(nvidia\): expand NIM model catalog from 3 to 38 models](https://github.com/openclaw/openclaw/pull/19710)

7889. [Codex/align delimiter parsing assertion with parser](https://github.com/openclaw/openclaw/pull/19814)

7890. [feishu channel config breaks after 2026.2.17 upgrade: 'unknown channel: feishu'](https://github.com/openclaw/openclaw/issues/19846)

7891. [Add remote-ssh/remote-k8s-pod/remote-docker for exec](https://github.com/openclaw/openclaw/pull/19904)

7892. [fix: Extract status code from error messages for empty 429 responses](https://github.com/openclaw/openclaw/pull/19926)

7893. [\[Bug\]: OpenClaw’s - LMStudio/OpenAI-Responses path does not forward previous response id.](https://github.com/openclaw/openclaw/issues/20013)

7894. [docs: animated SVG banner, contributors marquee & footer \[AI-assisted\] 🦞✨](https://github.com/openclaw/openclaw/pull/20046)

7895. [feat\(session\): Add channelGroups config\(optional config\) for shared cross-channel sessions](https://github.com/openclaw/openclaw/pull/20078)

7896. [fix\(gateway\): preserve control-ui scopes when dangerouslyDisableDeviceAuth is set](https://github.com/openclaw/openclaw/pull/20089)

7897. [security: MAESTRO threat mitigations \(LM-001, SC-003, AF-005, DI-006, EO-004, AE-001\)](https://github.com/openclaw/openclaw/pull/20106)

7898. [Telegram: fix cross-provider model checkmark in /models keyboard](https://github.com/openclaw/openclaw/pull/20136)

7899. [WhatsApp: normalize BR 9th-digit outbound targets](https://github.com/openclaw/openclaw/pull/20190)

7900. [feat: skills-audit — Phase 1 security scanner for installed skills](https://github.com/openclaw/openclaw/pull/20266)

7901. [fix\(cli\): include primary model in allowlist when adding fallbacks](https://github.com/openclaw/openclaw/pull/20275)

7902. [Matrix: render LaTeX for Element Desktop by emitting data-mx-maths in formatted body](https://github.com/openclaw/openclaw/pull/20286)

7903. [Security: scrub untrusted metadata from user-facing replies](https://github.com/openclaw/openclaw/pull/20301)

7904. [\[BUG\]: fix telegram webhook should wait for abort signal instead of returning](https://github.com/openclaw/openclaw/pull/20309)

7905. [feat\(heartbeat\): add circuit breaker for consecutive failures](https://github.com/openclaw/openclaw/pull/20341)

7906. [docs: fix bluebubbles add command](https://github.com/openclaw/openclaw/pull/20387)

7907. [fix\(googlechat\): prevent infinite auto-restart and ambiguous-target 401 \(fixes 20222\)](https://github.com/openclaw/openclaw/pull/20395)

7908. [Fix/tailscale device pairing](https://github.com/openclaw/openclaw/pull/20422)

7909. [feat\(slack\): extract and surface attachment notes in messages](https://github.com/openclaw/openclaw/pull/20480)

7910. [fix\(discord\): pass mediaLocalRoots to sendMessageDiscord](https://github.com/openclaw/openclaw/pull/20488)

7911. [fix\(queue\): partition followup routing safety \(rebased on latest main\)](https://github.com/openclaw/openclaw/pull/20490)

7912. [test\(utils\): add comprehensive unit tests for utility functions](https://github.com/openclaw/openclaw/pull/20496)

7913. [fix\(googlechat\): prevent health monitor restart loop and add JWT verification logging](https://github.com/openclaw/openclaw/pull/20551)

7914. [docs: add Community Projects section with OpenClaw Dashboard](https://github.com/openclaw/openclaw/pull/20619)

7915. [feat: add anthropic/claude-opus-4-6 to XHIGH MODEL REFS](https://github.com/openclaw/openclaw/pull/20620)

7916. [Security: replace SHA1 with SHA256 for hash generation](https://github.com/openclaw/openclaw/pull/20653)

7917. [Security: add length validation to browser evaluate function](https://github.com/openclaw/openclaw/pull/20657)

7918. [feat: agent lifecycle & parenting primitives](https://github.com/openclaw/openclaw/pull/20661)

7919. [fix 20495 & 20515: configure UX + Telegram media group fixes](https://github.com/openclaw/openclaw/pull/20674)

7920. [docs: add production VPS deployment guide](https://github.com/openclaw/openclaw/pull/20698)

7921. [feat\(hooks\): add outputDir config for session-memory hook](https://github.com/openclaw/openclaw/pull/20706)

7922. [fix\(signal\): forward replyTo as quoteTimestamp/quoteAuthor for native threading](https://github.com/openclaw/openclaw/pull/20732)

7923. [fix: skip auto-attaching tool MEDIA: paths already sent via message t…](https://github.com/openclaw/openclaw/pull/20735)

7924. [fix: zfs dockerfile pnpm hardlink](https://github.com/openclaw/openclaw/pull/20751)

7925. [fix\(markdown\): prevent triple newlines after blockquotes](https://github.com/openclaw/openclaw/pull/20795)

7926. [docs: add troubleshooting for A2UI bundling and missing node modules](https://github.com/openclaw/openclaw/pull/20843)

7927. [feat\(gateway\): Add /config HTTP endpoint for external dashboards](https://github.com/openclaw/openclaw/pull/20875)

7928. [docs: Fix quick wins - broken links, configure UX, Tailscale Aperture](https://github.com/openclaw/openclaw/pull/20892)

7929. [fix: strip thinking blocks with field-name signatures from OpenAI-compat sessions](https://github.com/openclaw/openclaw/pull/20945)

7930. [feat: expand Copilot model catalog with anthropic-messages API](https://github.com/openclaw/openclaw/pull/20947)

7931. [feat: per-agent model allowlist](https://github.com/openclaw/openclaw/pull/20954)

7932. [feat: Add comprehensive model configuration and discovery for various…](https://github.com/openclaw/openclaw/pull/20965)

7933. [docs: add cspell spell checking for documentation](https://github.com/openclaw/openclaw/pull/20974)

7934. [fix\(docs\): remove dead link to non-existent formal-models repo](https://github.com/openclaw/openclaw/pull/20986)

7935. [add cognee as community plugin](https://github.com/openclaw/openclaw/pull/20997)

7936. [fix\(tests\): resolve TypeScript type errors in CLI test files](https://github.com/openclaw/openclaw/pull/21027)

7937. [fix\(agent\): immediately abort active run on stop/abort message during…](https://github.com/openclaw/openclaw/pull/21115)

7938. [fix\(skills\): don't cache negative binary lookups](https://github.com/openclaw/openclaw/pull/21116)

7939. [fix\(security\): harden agent autonomy controls](https://github.com/openclaw/openclaw/pull/21136)

7940. [reply: add cancellable before reset guard for /new and /reset](https://github.com/openclaw/openclaw/pull/21155)

7941. [fix\(security\): harden data exposure controls](https://github.com/openclaw/openclaw/pull/21159)

7942. [fix\(tts\): send voice messages as Opus bubbles on Telegram](https://github.com/openclaw/openclaw/pull/21193)

7943. [feat: extraWorkspaceFiles config array for plugin-contributed Project Context files](https://github.com/openclaw/openclaw/issues/21198)

7944. [Introduce optional runtime lifecycle hooks for tool and model boundaries](https://github.com/openclaw/openclaw/pull/21224)

7945. [docs: clarify bind lan non-loopback access requires wss or tunnel \( 21158\)](https://github.com/openclaw/openclaw/pull/21233)

7946. [fix: GH 20607 prevent doctor from dropping custom config sections](https://github.com/openclaw/openclaw/pull/21240)

7947. [feat: plugin API support for MCP resource subscriptions \(api.subscribeToResource\)](https://github.com/openclaw/openclaw/issues/21251)

7948. [feat\(memory\): add Reciprocal Rank Fusion \(RRF\) as alternative fusion method](https://github.com/openclaw/openclaw/pull/21269)

7949. [fix\(cli\): include operator.read in default CLI scopes](https://github.com/openclaw/openclaw/pull/21476)

7950. [feat\(cron\): add direct-text flag to deliver text message directly \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/21485)

7951. [fix: auto-initialize agent sessions.json on agent creation](https://github.com/openclaw/openclaw/pull/21493)

7952. [fix 20871: update broken formal models repo link](https://github.com/openclaw/openclaw/pull/21502)

7953. [feat\(onboard\): add Cencori provider.](https://github.com/openclaw/openclaw/pull/21520)

7954. [MEDIA: parser in splitMediaFromOutput scans tool result content, causing ENAMETOOLONG/ENOENT on outbound messages](https://github.com/openclaw/openclaw/issues/21526)

7955. [Control UI: show approximate token count for core files in Agents …](https://github.com/openclaw/openclaw/pull/21587)

7956. [Feat/chatloop](https://github.com/openclaw/openclaw/pull/21596)

7957. [Feature: dmPolicy 'allowlist' should optionally notify owner of rejected DMs](https://github.com/openclaw/openclaw/issues/21630)

7958. [Feature request: automatic post-restart feedback to user on external channels](https://github.com/openclaw/openclaw/issues/21641)

7959. [Loopback connections require device pairing on every gateway restart \(2026.2.19\)](https://github.com/openclaw/openclaw/issues/21647)

7960. [\[Security\] System event format leaks via issue 20484 — enables Telegram/WhatsApp spoofing attacks](https://github.com/openclaw/openclaw/issues/21656)

7961. [Windows: missing windowsHide:true on child process.spawn causes console window flashes](https://github.com/openclaw/openclaw/issues/21678)

7962. [fix\(gateway\): unblock local spawn pairing and gated private-LAN ws](https://github.com/openclaw/openclaw/pull/21697)

7963. [feat\(agents\): add opt-in OpenAI payload logging for embedded runs](https://github.com/openclaw/openclaw/pull/21699)

7964. [feat\(config\): add custom commands to CommandsSchema](https://github.com/openclaw/openclaw/pull/21712)

7965. [fix\(plugin-sdk\): re-export missing plugin authoring types](https://github.com/openclaw/openclaw/pull/21732)

7966. [Nostr: enforce inbound DM policy and command authorization](https://github.com/openclaw/openclaw/pull/21778)

7967. [fix\(security\): restrict gateway ports to loopback by default](https://github.com/openclaw/openclaw/pull/21784)

7968. [feat\(TUI\): show main agent model in status footer](https://github.com/openclaw/openclaw/pull/21791)

7969. [fix: sanitize Bedrock toolUse.name in conversation history](https://github.com/openclaw/openclaw/pull/21873)

7970. [fix\(whatsapp\): propagate fromMe flag through DM message pipeline](https://github.com/openclaw/openclaw/pull/21890)

7971. [LINE: buildPeerId adds redundant 'group:' prefix, breaking binding route matching](https://github.com/openclaw/openclaw/issues/21907)

7972. [fix: handle symlinked media roots in local media checks](https://github.com/openclaw/openclaw/pull/21935)

7973. [fix\(cli\): models fallbacks add now includes primary model in allowlist](https://github.com/openclaw/openclaw/pull/21963)

7974. [Security: harden gateway and plugin trust boundaries](https://github.com/openclaw/openclaw/pull/21964)

7975. [Slack chat stream cleanup fails with missing recipient team id error](https://github.com/openclaw/openclaw/issues/21966)

7976. [chore: add knip dependency check and remove unused dependencies](https://github.com/openclaw/openclaw/pull/21979)

7977. [fix: propagate senderIsOwner to agent loop](https://github.com/openclaw/openclaw/pull/22022)

7978. [Security: Indirect prompt injection via URL link preview metadata](https://github.com/openclaw/openclaw/issues/22060)

7979. [fix\(gateway\): use loopback for self-connections regardless of bind mode](https://github.com/openclaw/openclaw/pull/22056)

7980. [fix\(web\): sanitize media errors to prevent PII leak](https://github.com/openclaw/openclaw/pull/22088)

7981. [fix\(whatsapp\): honor selfChatMode override for group mentions](https://github.com/openclaw/openclaw/pull/22106)

7982. [fix\(doctor\): warn when gateway is network-exposed without TLS](https://github.com/openclaw/openclaw/pull/22112)

7983. [Fix\(ui\): improve log formatting for JSON payloads](https://github.com/openclaw/openclaw/pull/22139)

7984. [Add ContextMemory integration guide](https://github.com/openclaw/openclaw/pull/22157)

7985. [fix: support xai tool stream and compat flags](https://github.com/openclaw/openclaw/pull/22175)

7986. [fix\(skills\): treat empty allowBundled array as block-all](https://github.com/openclaw/openclaw/pull/22198)

7987. [Presence log message says 'available' but actually sends 'unavailable'](https://github.com/openclaw/openclaw/issues/22200)

7988. [docs\(bluebubbles\): add dedicated Apple ID guidance and self-chat loop warning](https://github.com/openclaw/openclaw/pull/22209)

7989. [fix\(security\): harden gateway auth — audit logging, pairing, mode validation](https://github.com/openclaw/openclaw/pull/22227)

7990. [fix\(security\): redact sensitive data in session transcripts](https://github.com/openclaw/openclaw/pull/22231)

7991. [Android: security hardening to prevent screenshots of manual gateway settings](https://github.com/openclaw/openclaw/pull/22238)

7992. [ci: pin GitHub Actions to SHA and harden Dockerfiles](https://github.com/openclaw/openclaw/pull/22250)

7993. [fix: auto-approve local loopback pairing for role/scope upgrades](https://github.com/openclaw/openclaw/pull/22253)

7994. [fix: send button hidden by long node names or small screens](https://github.com/openclaw/openclaw/pull/22263)

7995. [fix: sanitize tool schemas for all Cloud Code Assist providers](https://github.com/openclaw/openclaw/pull/22321)

7996. [fix: first-token timeout + provider-level skip for model fallback](https://github.com/openclaw/openclaw/pull/22368)

7997. [chore: make prepare git hooks setup cross-platform](https://github.com/openclaw/openclaw/pull/22425)

7998. [feat\(telegram\): support sending original quality images](https://github.com/openclaw/openclaw/pull/22434)

7999. [\[Bug\]: HTTP 400: tools.27.custom.input schema: JSON schema is invalid. It must match JSON Schema draft](https://github.com/openclaw/openclaw/issues/29416)

8000. [fix\(diagnostics-otel\): wire OTLP exporter to emit traffic to configured endpoint 18794](https://github.com/openclaw/openclaw/pull/22478)

去重说明：本页按「标题 + URL」去重后展示。
