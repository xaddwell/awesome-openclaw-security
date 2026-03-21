# GitHub Security Event Records（GitHub 安全事件记录）

4001. [Feishu: fallback secret helpers when plugin-sdk exports are missing](https://github.com/openclaw/openclaw/pull/32849)

4002. [Slack: avoid socket-mode restart loops on transient disconnects](https://github.com/openclaw/openclaw/pull/32847)

4003. [fix\(whatsapp\): use fresh config for group gating to honor hot-reloaded allowlists](https://github.com/openclaw/openclaw/pull/26530)

4004. [Onboarding: print Slack manifest without note framing](https://github.com/openclaw/openclaw/pull/32737)

4005. [Config: accept agents.list\[\].mcp server definitions](https://github.com/openclaw/openclaw/pull/32731)

4006. [fix\(config\): skip redacted env vars in service install plan](https://github.com/openclaw/openclaw/pull/26567)

4007. [fix\(gateway\): bypass plaintext security check when SSH transport is configured](https://github.com/openclaw/openclaw/pull/26573)

4008. [fix\(models\): resolve gemini/ provider prefix and add Gemini forward-compat fallback](https://github.com/openclaw/openclaw/pull/26577)

4009. [Models: keep Moonshot CN baseUrl from config in merge mode](https://github.com/openclaw/openclaw/pull/32722)

4010. [Gateway: preserve runtime state in health and skip disabled allowlist warnings](https://github.com/openclaw/openclaw/pull/32715)

4011. [fix\(models\): redirect deprecated Google model IDs to their successors](https://github.com/openclaw/openclaw/pull/27005)

4012. [docs\(slack\): add copy-paste native slash command manifest](https://github.com/openclaw/openclaw/pull/32696)

4013. [fix\(gateway\): kill stale processes before restart to prevent port conflicts](https://github.com/openclaw/openclaw/pull/27013)

4014. [fix\(status\): make gateway vs CLI version skew explicit](https://github.com/openclaw/openclaw/pull/32685)

4015. [feat\(tools\): add Tavily as a supported web search provider](https://github.com/openclaw/openclaw/pull/27026)

4016. [fix\(daemon-cli\): avoid lsof-missing restart false timeout](https://github.com/openclaw/openclaw/pull/32679)

4017. [fix\(nextcloud-talk\): remove core-relative abort-signal import](https://github.com/openclaw/openclaw/pull/32675)

4018. [fix\(discord\): resolve cross-channel sends failing with stale session model](https://github.com/openclaw/openclaw/pull/27047)

4019. [fix\(daemon\): treat systemctl not-found as disabled for install checks](https://github.com/openclaw/openclaw/pull/32670)

4020. [fix\(discord\): coerce string booleans in channel-edit tool params](https://github.com/openclaw/openclaw/pull/27113)

4021. [fix\(slack\): print onboarding manifest as raw JSON for copy/paste](https://github.com/openclaw/openclaw/pull/32625)

4022. [fix\(matrix\): wire message tool asVoice/audioAsVoice into send path](https://github.com/openclaw/openclaw/pull/32617)

4023. [fix\(edit\): include file contents in mismatch error message](https://github.com/openclaw/openclaw/pull/27116)

4024. [fix\(models\): honor explicit provider apiKey/baseUrl over stale cache](https://github.com/openclaw/openclaw/pull/32612)

4025. [fix\(telegram\): use last sent message ID for reactions on split messages](https://github.com/openclaw/openclaw/pull/27128)

4026. [fix\(gateway\): filter NO REPLY messages from chat history endpoint](https://github.com/openclaw/openclaw/pull/27258)

4027. [fix\(telegram\): run message sent hooks for direct reply delivery](https://github.com/openclaw/openclaw/pull/32609)

4028. [fix\(providers\): guard against missing usage in Anthropic message start event](https://github.com/openclaw/openclaw/pull/27335)

4029. [fix\(config\): accept agents.list\[\].mcp.servers schema](https://github.com/openclaw/openclaw/pull/32604)

4030. [fix\(daemon\): re-bootstrap LaunchAgent on gateway start after stop](https://github.com/openclaw/openclaw/pull/27386)

4031. [fix\(telegram\): suppress superseded inter-tool streaming finals](https://github.com/openclaw/openclaw/pull/32600)

4032. [fix\(agents\): preserve Anthropic transcript signatures](https://github.com/openclaw/openclaw/pull/32595)

4033. [fix\(usage\): prefer non-zero token counts when providers return conflicting naming conventions](https://github.com/openclaw/openclaw/pull/27518)

4034. [fix\(gateway\): scope chat websocket fanout by session interest](https://github.com/openclaw/openclaw/pull/32592)

4035. [fix: preserve thinking signatures for Anthropic after compaction \( 27504\)](https://github.com/openclaw/openclaw/pull/27528)

4036. [fix: add firecrawl and readability to web fetch config schema \( 27373\)](https://github.com/openclaw/openclaw/pull/27538)

4037. [iMessage: suppress self-chat reflected echo duplicates](https://github.com/openclaw/openclaw/pull/32537)

4038. [fix: add Antigravity forward compat for Sonnet 4.6 and Gemini 3.1 Pro \( 27311\)](https://github.com/openclaw/openclaw/pull/27539)

4039. [fix: exclude non-reasoning models from thinking output inference \( 27533\)](https://github.com/openclaw/openclaw/pull/27553)

4040. [fix: strip ANSI escape sequences from skills list JSON output \( 27530\)](https://github.com/openclaw/openclaw/pull/27554)

4041. [fix: detect macOS system proxy for LaunchAgent plist generation \( 27228\)](https://github.com/openclaw/openclaw/pull/27555)

4042. [plugins: mark sqlite deps as native Jiti modules](https://github.com/openclaw/openclaw/pull/32114)

4043. [fix\(tools\): expose allowRfc2544BenchmarkRange in tools.web.fetch config](https://github.com/openclaw/openclaw/pull/27684)

4044. [Gateway/TUI: hide internal memory-flush prompts in chat history](https://github.com/openclaw/openclaw/pull/32068)

4045. [fix\(gateway\): allow loopback host bind fallback](https://github.com/openclaw/openclaw/pull/32035)

4046. [fix\(bluebubbles\): accept attachment-only messages with empty text \( 28066\)](https://github.com/openclaw/openclaw/pull/28131)

4047. [fix\(macos\): add system.run.prepare support for node mode](https://github.com/openclaw/openclaw/pull/31975)

4048. [fix\(agents\): strip tool use from errored/aborted messages to prevent cross-provider 400](https://github.com/openclaw/openclaw/pull/28132)

4049. [fix\(agents\): allow keyless native ollama auth fallback](https://github.com/openclaw/openclaw/pull/31910)

4050. [fix\(agents\): extend lifecycle error grace period for transient 429 errors](https://github.com/openclaw/openclaw/pull/28139)

4051. [fix\(reply\): always show auth fallback notices with reauth guidance](https://github.com/openclaw/openclaw/pull/31894)

4052. [fix\(models\): throttle implicit ollama discovery failures](https://github.com/openclaw/openclaw/pull/31863)

4053. [fix: stop leaking API key snippets in /models command output](https://github.com/openclaw/openclaw/pull/28341)

4054. [fix\(mentions\): ignore malformed mention pattern entries](https://github.com/openclaw/openclaw/pull/31861)

4055. [fix: pass hasGroupAllowFrom to resolveChannelGroupPolicy in Telegram and iMessage](https://github.com/openclaw/openclaw/pull/28343)

4056. [fix\(infra\): treat undici terminated aborts as transient](https://github.com/openclaw/openclaw/pull/31860)

4057. [fix: pass ssrfPolicy from config to web fetch SSRF guard](https://github.com/openclaw/openclaw/pull/28349)

4058. [fix\(models\): support OpenAI-compatible unknown model ids](https://github.com/openclaw/openclaw/pull/31853)

4059. [fix\(feishu\): debounce block streaming card updates to prevent mobile duplicates](https://github.com/openclaw/openclaw/pull/34014)

4060. [fix\(agents\): fallback for thinking-only assistant outputs](https://github.com/openclaw/openclaw/pull/31703)

4061. [fix\(cli\): initialize compinit when zsh compdef is unavailable](https://github.com/openclaw/openclaw/pull/31692)

4062. [fix\(sandbox\): allow write tool mkdirp for valid workspace paths](https://github.com/openclaw/openclaw/pull/34115)

4063. [fix\(acp\): close runtime handle when agent dispatch fails after init](https://github.com/openclaw/openclaw/pull/34120)

4064. [fix\(cli\): add direct fallback hints for update failures](https://github.com/openclaw/openclaw/pull/31669)

4065. [fix\(agents\): disable Claude 1M context by default for claude-cli](https://github.com/openclaw/openclaw/pull/31651)

4066. [fix\(gateway\): prevent duplicate delivery of queued messages](https://github.com/openclaw/openclaw/pull/34132)

4067. [fix\(cli\): prefer .nop launchd plist in start hints](https://github.com/openclaw/openclaw/pull/31646)

4068. [fix\(synology-chat,voice-call\): wrap JSON.parse in try-catch for external input](https://github.com/openclaw/openclaw/pull/35668)

4069. [docs\(macOS\): clarify kickstart vs bootstrap launchctl flows](https://github.com/openclaw/openclaw/pull/31637)

4070. [fix\(bluebubbles\): preserve iMessage service info in chat guid normalization](https://github.com/openclaw/openclaw/pull/35672)

4071. [fix\(discord\): honor agent-scoped media roots in monitor replies](https://github.com/openclaw/openclaw/pull/31636)

4072. [Plugins: expose runtime.system.requestHeartbeatNow](https://github.com/openclaw/openclaw/pull/31579)

4073. [fix\(ui,export-html,voice-call\): guard base64 decode and type-check media payload](https://github.com/openclaw/openclaw/pull/35678)

4074. [fix\(cli,line,oauth\): guard URL parsing and encodeURIComponent inputs](https://github.com/openclaw/openclaw/pull/35701)

4075. [CI: skip macOS TS tests when run node is false](https://github.com/openclaw/openclaw/pull/31557)

4076. [fix\(telegram\): suppress error notifications in group chats](https://github.com/openclaw/openclaw/pull/35711)

4077. [Agent UX: show clear hint for missing provider API keys](https://github.com/openclaw/openclaw/pull/31554)

4078. [fix\(feishu\): check response.ok before JSON parse in streaming card API calls](https://github.com/openclaw/openclaw/pull/35714)

4079. [fix\(discord\): add autoThread to DiscordGuildChannelConfig type](https://github.com/openclaw/openclaw/pull/35724)

4080. [fix\(security\): include Gemini, Grok, and Kimi in web search key audit](https://github.com/openclaw/openclaw/pull/35726)

4081. [Control UI: persist cron none-delivery edits](https://github.com/openclaw/openclaw/pull/31146)

4082. [fix\(whatsapp\): distinguish allowFrom denial from invalid E.164 format](https://github.com/openclaw/openclaw/pull/35729)

4083. [Exec approvals: support unique short-id resolution](https://github.com/openclaw/openclaw/pull/31117)

4084. [fix\(agents\): default cleanup to "delete" for run-mode subagent spawns](https://github.com/openclaw/openclaw/pull/35730)

4085. [Version: prefer module metadata over OPENCLAW BUNDLED VERSION](https://github.com/openclaw/openclaw/pull/31112)

4086. [fix\(telegram\): add editMessage and createForumTopic to actions schema](https://github.com/openclaw/openclaw/pull/35736)

4087. [fix\(model\): correctly parse /model auth profile ids containing @](https://github.com/openclaw/openclaw/pull/30915)

4088. [fix\(telegram\): check response.ok before response.json\(\) in probe and audit](https://github.com/openclaw/openclaw/pull/35737)

4089. [fix\(plugins\): suppress duplicate warnings for same package identity](https://github.com/openclaw/openclaw/pull/30914)

4090. [fix\(agents\): refresh bootstrap cache with configurable TTL](https://github.com/openclaw/openclaw/pull/30913)

4091. [fix: honor legacy heartbeat.model override in heartbeat runs](https://github.com/openclaw/openclaw/pull/30902)

4092. [fix\(ui\): add serverVersion fallback to Control UI version badge](https://github.com/openclaw/openclaw/pull/35742)

4093. [fix\(telegram\): add elevated allowFrom fallback in channel dock](https://github.com/openclaw/openclaw/pull/30895)

4094. [fix\(gateway\): wrap JSON.parse in try-catch for plugin manifest and delivery queue](https://github.com/openclaw/openclaw/pull/35743)

4095. [fix\(agents\): retry Anthropic signed-thinking mismatch with stripped history blocks](https://github.com/openclaw/openclaw/pull/30864)

4096. [fix\(plugins\): defensive guards for export-html entries and thread-ownership resp.json](https://github.com/openclaw/openclaw/pull/35746)

4097. [fix\(doctor\): add macOS Automation process-context guidance](https://github.com/openclaw/openclaw/pull/30858)

4098. [fix\(gateway\): use gateway config for cron agent resolution instead of loadConfig\(\)](https://github.com/openclaw/openclaw/pull/35753)

4099. [fix\(plugins\): guard null group.name and friend.displayName in zalouser](https://github.com/openclaw/openclaw/pull/35816)

4100. [fix\(models\): keep openai gpt-5.3-codex on openai provider \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30849)

4101. [fix\(gateway\): wrap decodeURIComponent in try-catch for URL/URI parsing](https://github.com/openclaw/openclaw/pull/35819)

4102. [fix\(delivery\): make queue recovery max retries configurable \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30843)

4103. [fix\(auto-reply\): emit unscheduled reminder guidance as separate system note \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30836)

4104. [fix\(plugins\): defensive guards for twitch and voice-call plugins](https://github.com/openclaw/openclaw/pull/35824)

4105. [fix\(mattermost\): pass mediaLocalRoots to outbound media loading \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30835)

4106. [fix\(plugins\): add missing error handlers for spawn and chokidar watcher](https://github.com/openclaw/openclaw/pull/35927)

4107. [fix\(webchat\): treat attachment-only image turns as media-bearing \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30820)

4108. [fix\(gateway\): guard Buffer.from\(base64\) and new URL\(\) against malformed input](https://github.com/openclaw/openclaw/pull/35928)

4109. [fix\(models\): normalize auth profile env templates for apiKey fallback \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30817)

4110. [fix\(plugins\): guard new URL\(\) and Buffer.from\(\) in webhook, docx, signal](https://github.com/openclaw/openclaw/pull/35931)

4111. [fix\(tts\): honor explicit configured provider over persisted prefs \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30814)

4112. [fix\(config\): use explicit Claude Sonnet default for OpenRouter instead of auto-routing](https://github.com/openclaw/openclaw/pull/35943)

4113. [fix\(memory\): serialize local embedding context calls \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30722)

4114. [fix: add defensive guards for null response and spawn error handlers](https://github.com/openclaw/openclaw/pull/35958)

4115. [fix\(exec\): map sandbox /workspace workdir to host path \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30720)

4116. [fix\(config\): accept deprecated controlUi keys to prevent startup failure on upgrade](https://github.com/openclaw/openclaw/pull/35961)

4117. [fix\(agents\): sanitize NO REPLY fallback tool-trace leakage \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30717)

4118. [fix\(usage\): fail-open provider usage fetch errors \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30707)

4119. [fix\(gateway\): let dangerouslyDisableDeviceAuth fully bypass device identity check](https://github.com/openclaw/openclaw/pull/35966)

4120. [fix\(bluebubbles\): preserve iMessage/SMS service info in chat guid normalization](https://github.com/openclaw/openclaw/pull/36001)

4121. [fix\(models\): refresh merged provider baseUrl from config \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30706)

4122. [fix\(gateway\): prefer runtime version over stale service env \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30700)

4123. [fix\(feishu\): harden streaming card error handling to prevent stale session state](https://github.com/openclaw/openclaw/pull/36018)

4124. [fix\(telegram\): expose direct message ids in inbound metadata \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30696)

4125. [fix\(telegram\): retry once on transient media group photo fetch failure](https://github.com/openclaw/openclaw/pull/36048)

4126. [fix\(reply\): retry empty text-only model responses once \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30694)

4127. [fix\(agents\): inject default tool choice for openai-responses on streamSimple path](https://github.com/openclaw/openclaw/pull/36067)

4128. [fix\(reply\): dedupe restart drain error floods per route \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30691)

4129. [fix\(agents\): recognize Ollama context overflow error for auto-compaction](https://github.com/openclaw/openclaw/pull/36074)

4130. [fix\(reply\): dedupe followup queue message ids across drain cycles \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30688)

4131. [feat\(feishu-doc\): add configurable create permission grants \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30619)

4132. [fix\(agents\): use max instead of min for context window cache across providers](https://github.com/openclaw/openclaw/pull/36080)

4133. [fix\(cli\): sync dirty memory index before search \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30598)

4134. [fix\(agents\): default tool choice to auto for openai-responses on streamSimple path](https://github.com/openclaw/openclaw/pull/36091)

4135. [fix\(telegram\): cleanup ack reactions on NO REPLY turns \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30590)

4136. [fix\(tui\): add /deliver command and clear stale deliveryContext on toggle-off](https://github.com/openclaw/openclaw/pull/36095)

4137. [fix\(telegram\): enforce outbound allowTo recipient allowlist \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30588)

4138. [fix\(gateway\): make busy-activity stuck threshold configurable and raise default](https://github.com/openclaw/openclaw/pull/36096)

4139. [fix\(gemini-cli-auth\): harden windows oauth credential discovery \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30576)

4140. [fix\(browser\): auto-detect proxy env vars and pass --proxy-server to Chrome](https://github.com/openclaw/openclaw/pull/36097)

4141. [fix\(browser\): extend start timeout for openclaw profiles \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30575)

4142. [fix\(config\): allow partial provider overrides so headers-only configs work](https://github.com/openclaw/openclaw/pull/36099)

4143. [fix\(gateway\): register OpenResponses runs for chat.abort \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30568)

4144. [fix\(memory\): enable WAL journal mode for SQLite memory index](https://github.com/openclaw/openclaw/pull/36107)

4145. [fix\(podman\): relabel SELinux bind mounts for config access \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30563)

4146. [fix\(gateway\): surface clean channel exits in runtime diagnostics \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30559)

4147. [fix\(agents\): guard null stream result after LLM timeout](https://github.com/openclaw/openclaw/pull/36112)

4148. [feat\(telegram\): send native location pins \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30550)

4149. [fix\(matrix\): retry on M LIMIT EXCEEDED to prevent message loss](https://github.com/openclaw/openclaw/pull/36115)

4150. [feat\(telegram\): add pin/unpin message actions \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30545)

4151. [fix\(onboarding\): separate OpenAI API key and Codex OAuth groups \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30541)

4152. [fix\(feishu\): flush dropped block text on idle for block-only turns](https://github.com/openclaw/openclaw/pull/36124)

4153. [fix\(gateway\): make start idempotent when already running \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30537)

4154. [fix\(gateway\): normalize flat tool definitions before validation](https://github.com/openclaw/openclaw/pull/36139)

4155. [fix\(prompt\): enforce tool-first behavior for tool-backed tasks](https://github.com/openclaw/openclaw/pull/30526)

4156. [fix\(agents\): extend Gemini 3.1 forward-compat to google provider](https://github.com/openclaw/openclaw/pull/36145)

4157. [fix\(agents\): strip pipe-delimited suffix from tool call IDs for Codex API](https://github.com/openclaw/openclaw/pull/36153)

4158. [docs\(browser\): add browser automation best-practices playbook](https://github.com/openclaw/openclaw/pull/30523)

4159. [fix\(process\): share command queue runtime across duplicated bundles](https://github.com/openclaw/openclaw/pull/30516)

4160. [fix\(llm-task\): add type field to input and schema tool parameters](https://github.com/openclaw/openclaw/pull/36158)

4161. [fix\(gateway\): surface real connect handshake errors instead of generic close reason](https://github.com/openclaw/openclaw/pull/30503)

4162. [fix\(auto-reply\): surface rate-limit and overload errors instead of silent empty response](https://github.com/openclaw/openclaw/pull/36169)

4163. [fix\(reply\): avoid swallowing equal-timestamp follow-ups after /stop](https://github.com/openclaw/openclaw/pull/30494)

4164. [fix\(gateway\): create transcript file on chat.inject when missing](https://github.com/openclaw/openclaw/pull/36171)

4165. [fix\(agents\): add google/google-vertex forward-compat for gemini-3.1 fallback models](https://github.com/openclaw/openclaw/pull/36173)

4166. [fix\(agents\): surface model catalog warning in sessions spawn when override model is not in catalog](https://github.com/openclaw/openclaw/pull/36191)

4167. [fix\(agents\): normalize tool choice for MiniMax reasoning models](https://github.com/openclaw/openclaw/pull/36195)

4168. [fix\(ui\): allow saving model/tool toggles for disk-only agents in Control UI](https://github.com/openclaw/openclaw/pull/36209)

4169. [fix\(message-tool\): use agent-scoped media roots for path validation](https://github.com/openclaw/openclaw/pull/36219)

4170. [fix\(whatsapp\): auto-populate participant for group reactions from inbound context](https://github.com/openclaw/openclaw/pull/36228)

4171. [fix\(onboard\): use explicit Claude Sonnet default instead of openrouter/auto](https://github.com/openclaw/openclaw/pull/36239)

4172. [feat\(reminder-guard\): expand follow-up promise detection with CN and EN patterns](https://github.com/openclaw/openclaw/pull/36241)

4173. [fix\(heartbeat\): prevent node notification wake from overriding configured heartbeat.session](https://github.com/openclaw/openclaw/pull/36244)

4174. [fix\(sessions\): clear contextTokens on model switch](https://github.com/openclaw/openclaw/pull/36268)

4175. [fix\(ui\): include bootstrap serverVersion in version badge fallback chain](https://github.com/openclaw/openclaw/pull/36269)

4176. [fix\(tools\): respect perplexity baseUrl and model config in web search](https://github.com/openclaw/openclaw/pull/36275)

4177. [fix\(gateway\): skip internal-channel label in deriveSessionOrigin](https://github.com/openclaw/openclaw/pull/36276)

4178. [fix\(ui\): reload active file content on Core Files refresh](https://github.com/openclaw/openclaw/pull/36279)

4179. [fix\(telegram\): delete stale preview message on fallback send to prevent duplicates](https://github.com/openclaw/openclaw/pull/36285)

4180. [fix\(gateway\): suppress system event when hook deliver is false](https://github.com/openclaw/openclaw/pull/36342)

4181. [fix\(cron\): persist payload.fallbacks on cron.update](https://github.com/openclaw/openclaw/pull/36356)

4182. [fix\(telegram\): compare provider+model when marking selected model in keyboard](https://github.com/openclaw/openclaw/pull/36359)

4183. [fix\(discord\): return error reply for unauthorized slash commands instead of silent timeout](https://github.com/openclaw/openclaw/pull/36362)

4184. [fix\(ui\): add execCommand fallback for clipboard copy on Windows](https://github.com/openclaw/openclaw/pull/36365)

4185. [fix\(gateway\): bind lan to :: for dual-stack IPv4+IPv6 support](https://github.com/openclaw/openclaw/pull/36366)

4186. [fix\(plugins\): deduplicate repeated "duplicate plugin id" warnings across config reloads](https://github.com/openclaw/openclaw/pull/36371)

4187. [fix\(cli\): include openclaw.mjs in service refresh entrypoint candidates](https://github.com/openclaw/openclaw/pull/36390)

4188. [fix\(skills\): broaden skill-creator trigger description for edit/refactor tasks](https://github.com/openclaw/openclaw/pull/36397)

4189. [fix\(gateway\): add operator.write to scope hierarchy \( 22574\)](https://github.com/openclaw/openclaw/pull/22583)

4190. [fix\(cli\): stop browser control service when agent command exits](https://github.com/openclaw/openclaw/pull/36409)

4191. [fix\(agents\): strip constraint keywords from tool schemas for Ollama/llama.cpp](https://github.com/openclaw/openclaw/pull/36415)

4192. [fix\(voice-call\): hardcode thinkLevel to off for latency-sensitive voice responses \( 22423\)](https://github.com/openclaw/openclaw/pull/22477)

4193. [fix\(agents\): honour explicit contextWindow/maxTokens overrides in model merge](https://github.com/openclaw/openclaw/pull/36419)

4194. [fix\(media\): reject null-literal and empty buffers in saveMediaBuffer](https://github.com/openclaw/openclaw/pull/36424)

4195. [fix\(config\): pass top-level env.vars into sandbox docker environment](https://github.com/openclaw/openclaw/pull/36429)

4196. [feat\(cli\): add --session-key option to openclaw agent command](https://github.com/openclaw/openclaw/pull/36448)

4197. [fix\(whatsapp\): distinguish allowFrom rejection from E.164 format error](https://github.com/openclaw/openclaw/pull/36453)

4198. [feat\(gateway\): make stale-socket detection threshold configurable](https://github.com/openclaw/openclaw/pull/36454)

4199. [feat\(discord\): add channelPolicy option for guild per-channel overrides](https://github.com/openclaw/openclaw/pull/36497)

4200. [fix\(daemon\): handle systemctl is-enabled exit code 1 with no status text](https://github.com/openclaw/openclaw/pull/36513)

4201. [fix\(gateway\): route TUI messages with surface "tui" instead of "webchat"](https://github.com/openclaw/openclaw/pull/36526)

4202. [fix\(agents\): surface error detail in subagent failure announcements](https://github.com/openclaw/openclaw/pull/36541)

4203. [fix\(agents\): make reasoning level static in system prompt for cache stability](https://github.com/openclaw/openclaw/pull/36555)

4204. [fix\(discord\): enforce ID-only matching for system owner authorization](https://github.com/openclaw/openclaw/pull/36565)

4205. [fix\(pairing\): harden path normalization against directory traversal](https://github.com/openclaw/openclaw/pull/36568)

4206. [fix\(cron\): surface explicit rejection reason when webhook destination is invalid](https://github.com/openclaw/openclaw/pull/36571)

4207. [fix\(discord\): align doctor/skills-status Discord token detection with runtime checks](https://github.com/openclaw/openclaw/pull/36577)

4208. [fix\(voice-call\): defer initial message to onConnect when streaming is enabled](https://github.com/openclaw/openclaw/pull/36894)

4209. [fix\(gateway\): suppress heartbeat prompt and HEARTBEAT OK in webchat chat.history](https://github.com/openclaw/openclaw/pull/36899)

4210. [feat\(infra\): add AI provider retry runner with backoff for transient 429/529 errors](https://github.com/openclaw/openclaw/pull/36907)

4211. [fix\(ui\): catch marked.js recursion errors and fall back to escaped text](https://github.com/openclaw/openclaw/pull/28829)

4212. [fix\(daemon\): allow gateway start to recover from a previous stop on macOS](https://github.com/openclaw/openclaw/pull/28833)

4213. [fix\(ui\): align config tab styling with other Control UI tabs](https://github.com/openclaw/openclaw/pull/28836)

4214. [fix\(paths\): guard HOME against cross-platform mismatch on state path resolution](https://github.com/openclaw/openclaw/pull/28858)

4215. [fix\(agents\): disable developer role compatibility flag for vLLM provider](https://github.com/openclaw/openclaw/pull/28867)

4216. [fix\(update\): stop launchd gateway before detached restart](https://github.com/openclaw/openclaw/pull/28929)

4217. [fix\(plugins\): ship diagnostics-otel runtime deps in core package](https://github.com/openclaw/openclaw/pull/28934)

4218. [fix\(telegram\): treat text mention links as explicit bot mentions](https://github.com/openclaw/openclaw/pull/28939)

4219. [fix\(agents\): harden NVIDIA MiniMax payload compatibility \( 28516\)](https://github.com/openclaw/openclaw/pull/28955)

4220. [fix\(gateway\): apply hot-reloaded defaults after session reset](https://github.com/openclaw/openclaw/pull/29251)

4221. [fix\(gateway\): prevent silent restart-sentinel wake drops](https://github.com/openclaw/openclaw/pull/29255)

4222. [fix\(secrets\): prevent keyRef downgrade on runtime writeback](https://github.com/openclaw/openclaw/pull/29261)

4223. [fix\(reply\): stop post-compaction audit memory path loops](https://github.com/openclaw/openclaw/pull/29268)

4224. [fix\(agents\): avoid billing false-positives in assistant sanitization](https://github.com/openclaw/openclaw/pull/29307)

4225. [fix\(agents\): prevent non-vision image history poison loop](https://github.com/openclaw/openclaw/pull/29309)

4226. [fix\(telegram\): stop dropping peer-bound allowlist groups](https://github.com/openclaw/openclaw/pull/29317)

4227. [fix\(models\): honor explicit provider baseUrl updates in merge mode](https://github.com/openclaw/openclaw/pull/29339)

4228. [fix\(signal\): enforce requireMention with mention metadata fallback](https://github.com/openclaw/openclaw/pull/29345)

4229. [fix\(tools\): normalize quoted edit/read file paths](https://github.com/openclaw/openclaw/pull/29347)

4230. [fix\(ui\): retry connect with token-only auth on stale device signatures](https://github.com/openclaw/openclaw/pull/29349)

4231. [fix\(gateway\): avoid crash-loop when controlUi origins are unset](https://github.com/openclaw/openclaw/pull/29395)

4232. [fix\(msteams\): preserve multi-block top-level replies in personal chats](https://github.com/openclaw/openclaw/pull/29397)

4233. [fix\(daemon\): avoid stale launchagent token precedence drift](https://github.com/openclaw/openclaw/pull/29419)

4234. [fix\(matrix\): render markdown tables as HTML table markup](https://github.com/openclaw/openclaw/pull/29423)

4235. [fix\(memory\): honor legacy top-level memorySearch defaults](https://github.com/openclaw/openclaw/pull/29439)

4236. [fix\(agents\): normalize catch-all tool schemas for anthropic](https://github.com/openclaw/openclaw/pull/29444)

4237. [fix\(bluebubbles\): prefer private API for plain sends](https://github.com/openclaw/openclaw/pull/29447)

4238. [fix\(agents\): warn when bootstrap files live in agentDir](https://github.com/openclaw/openclaw/pull/29450)

4239. [fix\(compaction\): skip stale startup file refs in context refresh](https://github.com/openclaw/openclaw/pull/29453)

4240. [fix\(tui\): ignore setRawMode EBADF during SIGTERM shutdown](https://github.com/openclaw/openclaw/pull/29461)

4241. [fix\(gateway\): honor message channel header in openai chat](https://github.com/openclaw/openclaw/pull/29464)

4242. [fix\(auto-reply\): pass sessionKey through outbound delivery routing](https://github.com/openclaw/openclaw/pull/29465)

4243. [fix\(hooks\): ignore timeout text when generating memory slugs](https://github.com/openclaw/openclaw/pull/29467)

4244. [fix\(subagents\): raise sessions spawn gateway timeout budget](https://github.com/openclaw/openclaw/pull/29468)

4245. [docs\(skills\): clarify heartbeat target requirement for auto-notify](https://github.com/openclaw/openclaw/pull/29471)

4246. [fix\(message\): keep stable user message id for reaction fallback](https://github.com/openclaw/openclaw/pull/29522)

4247. [fix\(followup\): preserve queued messages across abort paths](https://github.com/openclaw/openclaw/pull/29532)

4248. [fix\(telegram\): deliver standalone markdown image links as media](https://github.com/openclaw/openclaw/pull/29712)

4249. [fix\(line\): enforce LINE group mention gating](https://github.com/openclaw/openclaw/pull/29786)

4250. [fix\(heartbeat\): retry soon after requests-in-flight skips](https://github.com/openclaw/openclaw/pull/29787)

4251. [fix\(config\): accept agents.list\[\].params in schema](https://github.com/openclaw/openclaw/pull/29789)

4252. [docs\(agents\): align memory guidance with runtime policy](https://github.com/openclaw/openclaw/pull/29790)

4253. [fix\(usage\): support flat numeric usage.cost values](https://github.com/openclaw/openclaw/pull/30223)

4254. [fix\(models\): prefer config baseUrl over stale models.json values](https://github.com/openclaw/openclaw/pull/30225)

4255. [fix\(gateway\): honor device-auth bypass after successful control-ui auth](https://github.com/openclaw/openclaw/pull/30227)

4256. [fix\(terminal\): use explicit foreground color in CLI note boxes](https://github.com/openclaw/openclaw/pull/30267)

4257. [fix\(agents\): defer thread binding until after agent run is submitted](https://github.com/openclaw/openclaw/pull/30283)

4258. [fix\(discord\): route outbound REST by account proxy token](https://github.com/openclaw/openclaw/pull/30288)

4259. [fix\(tui\): preserve pre-tool streamed text on final render](https://github.com/openclaw/openclaw/pull/30289)

4260. [fix\(bedrock\): guard blank text content blocks before request send](https://github.com/openclaw/openclaw/pull/30290)

4261. [fix\(anthropic\): avoid mutating assistant turns with thinking blocks](https://github.com/openclaw/openclaw/pull/30292)

4262. [fix\(ui\): prevent agent skills panel from clearing when clicking the resolved default agent](https://github.com/openclaw/openclaw/pull/30294)

4263. [perf\(build\): merge small chunks to reduce dist file count for Windows startup](https://github.com/openclaw/openclaw/pull/30298)

4264. [fix\(ollama\): use native stream for compat endpoints](https://github.com/openclaw/openclaw/pull/30312)

4265. [fix\(ui\): prevent stack overflow when uploading large images in webchat](https://github.com/openclaw/openclaw/pull/30330)

4266. [fix\(secrets\): include stderr and stdin-hint in exec provider error for exit code 2](https://github.com/openclaw/openclaw/pull/30342)

4267. [fix\(ui\): keep main session title stable after chat refresh](https://github.com/openclaw/openclaw/pull/30377)

4268. [fix\(security\): detect Linux UFW without relying on PATH](https://github.com/openclaw/openclaw/pull/30442)

4269. [fix\(agents\): keep manual model selection as primary candidate](https://github.com/openclaw/openclaw/pull/30544)

4270. [fix\(config\): migrate legacy model/provider/control-ui keys](https://github.com/openclaw/openclaw/pull/30566)

4271. [fix\(plugins\): resolve bundled fallback from bare plugin specs](https://github.com/openclaw/openclaw/pull/30614)

4272. [fix\(acpx\): make doctor resilient to nvs PATH gaps](https://github.com/openclaw/openclaw/pull/30629)

4273. [fix\(agents\): make embedded connection errors actionable](https://github.com/openclaw/openclaw/pull/30639)

4274. [fix\(config\): tolerate legacy discord channel keys from config writes](https://github.com/openclaw/openclaw/pull/30660)

4275. [fix\(matrix\): buffer mention-gated room context before bot ping](https://github.com/openclaw/openclaw/pull/30719)

4276. [fix\(tools\): expand tilde in toRelativePathInRoot path validation](https://github.com/openclaw/openclaw/pull/30788)

4277. [fix\(usage\): prevent negative token counts for OpenAI-format cache stats](https://github.com/openclaw/openclaw/pull/30791)

4278. [fix\(skills\): add ref counting to env override reverter for concurrent runs](https://github.com/openclaw/openclaw/pull/30793)

4279. [fix\(gateway\): avoid blocking event loop on large session JSONL files](https://github.com/openclaw/openclaw/pull/30795)

4280. [fix\(ui\): clear lastError on successful chat final event](https://github.com/openclaw/openclaw/pull/30799)

4281. [fix\(discord\): log attachment download failures and add fetch timeout](https://github.com/openclaw/openclaw/pull/30800)

4282. [fix\(telegram\): resume polling from persisted offset on restart](https://github.com/openclaw/openclaw/pull/30802)

4283. [fix\(skills\): parse envHelp metadata and instruct agent to use howToGet](https://github.com/openclaw/openclaw/pull/30803)

4284. [fix\(tts\): use ogg-opus for Edge TTS on voice-bubble channels \(Feishu\)](https://github.com/openclaw/openclaw/pull/31126)

4285. [fix: add watchdog interval to re-arm heartbeat timer after first batch \( 31139\)](https://github.com/openclaw/openclaw/pull/31161)

4286. [fix: use VERSION constant for dashboard version instead of stale env vars \( 31119\)](https://github.com/openclaw/openclaw/pull/31162)

4287. [fix: resolve Mattermost thread root ID when reply to current targets a threaded reply \( 30977\)](https://github.com/openclaw/openclaw/pull/31167)

4288. [fix: auto-convert newlines to hard breaks for Discord bot messages \( 30962\)](https://github.com/openclaw/openclaw/pull/31170)

4289. [feat\(gateway\): detect exec/sandbox config conflicts at startup](https://github.com/openclaw/openclaw/pull/31230)

4290. [fix\(telegram\): delete stale preview immediately on model fallback retry](https://github.com/openclaw/openclaw/pull/31290)

4291. [feat\(agents\): include resolvedModel in agent:bootstrap hook context](https://github.com/openclaw/openclaw/pull/31297)

4292. [fix\(agents\): default api to openai-completions for inline provider models](https://github.com/openclaw/openclaw/pull/31300)

4293. [feat\(hooks\): support session:end events in session-memory hook](https://github.com/openclaw/openclaw/pull/31309)

4294. [fix\(agents\): validate agentId existence before creating workspace in sessions spawn](https://github.com/openclaw/openclaw/pull/31321)

4295. [feat\(slack\): support per-channel replyToMode override](https://github.com/openclaw/openclaw/pull/31341)

4296. [fix\(daemon\): enable service before bootstrap in LaunchAgent restart](https://github.com/openclaw/openclaw/pull/31353)

4297. [fix\(session\): treat types omitted from resetByType as persistent](https://github.com/openclaw/openclaw/pull/31373)

4298. [fix\(discord\): add task timeout to prevent channel queue stalling](https://github.com/openclaw/openclaw/pull/34137)

4299. [fix\(gateway\): prevent webchat replies from routing to external channels](https://github.com/openclaw/openclaw/pull/34343)

4300. [fix\(agents\): mount bundled skills directory in sandbox containers](https://github.com/openclaw/openclaw/pull/34352)

4301. [fix\(discord\): only inject thread starter for new thread sessions](https://github.com/openclaw/openclaw/pull/34356)

4302. [fix\(gateway\): enable delivery for inter-session messages to bound channels](https://github.com/openclaw/openclaw/pull/34361)

4303. [fix\(discord\): fall back to DM when channel:ID yields Unknown Channel](https://github.com/openclaw/openclaw/pull/34374)

4304. [fix\(discord\): use guild id as source of truth for DM classification](https://github.com/openclaw/openclaw/pull/34416)

4305. [fix\(gateway\): derive heartbeat delivery target from channel session key](https://github.com/openclaw/openclaw/pull/34424)

4306. [fix\(telegram\): resolve relative MEDIA paths against localRoots](https://github.com/openclaw/openclaw/pull/34441)

4307. [fix\(matrix\): use fetch for media download to prevent large file truncation](https://github.com/openclaw/openclaw/pull/34445)

4308. [fix\(cron\): retry startup-interrupted jobs instead of silently skipping them](https://github.com/openclaw/openclaw/pull/34457)

4309. [docs\(agents\): update memory search descriptions to reflect recursive glob](https://github.com/openclaw/openclaw/pull/34585)

4310. [fix\(security\): prevent maskApiKey from leaking full key on short inputs](https://github.com/openclaw/openclaw/pull/34586)

4311. [fix\(security\): include web search keys in doctor audit surface](https://github.com/openclaw/openclaw/pull/34587)

4312. [feat\(commands\): include model call count in /usage output](https://github.com/openclaw/openclaw/pull/34588)

4313. [feat\(feishu\): parse interactive card content in merge forward sub-messages](https://github.com/openclaw/openclaw/pull/34589)

4314. [feat\(slack\): add unfurl links and unfurl media config options](https://github.com/openclaw/openclaw/pull/34593)

4315. [fix\(slack\): propagate threadId and toolContext for read action](https://github.com/openclaw/openclaw/pull/34595)

4316. [fix\(security\): whitelist profile-specific workspace directories](https://github.com/openclaw/openclaw/pull/34597)

4317. [fix\(channels\): suppress implicit mentions when requireMention is true](https://github.com/openclaw/openclaw/pull/34599)

4318. [feat\(config\): normalize Brave web search key to tools.web.search.brave.apiKey](https://github.com/openclaw/openclaw/pull/34600)

4319. [feat\(config\): add suppressMutatingToolErrors to silence edit/write warnings](https://github.com/openclaw/openclaw/pull/34608)

4320. [fix\(gateway\): include screen.record in macOS platform allowlist](https://github.com/openclaw/openclaw/pull/34615)

4321. [feat\(gateway\): signal typing indicator during context compaction](https://github.com/openclaw/openclaw/pull/34619)

4322. [fix\(matrix\): thread accountId through action dispatch chain](https://github.com/openclaw/openclaw/pull/34628)

4323. [fix\(cli\): decouple Node version from installation method in doctor warning](https://github.com/openclaw/openclaw/pull/34638)

4324. [fix\(delivery\): prevent webchat reply duplication from cross-channel retry](https://github.com/openclaw/openclaw/pull/34640)

4325. [fix\(auth\): read apiKey field from api key credential profiles](https://github.com/openclaw/openclaw/pull/34671)

4326. [fix\(gateway\): bind to dual-stack address for lan mode](https://github.com/openclaw/openclaw/pull/34672)

4327. [feat\(config\): make embedded agent LLM-request timeout configurable](https://github.com/openclaw/openclaw/pull/34673)

4328. [fix\(tui\): prefer assistant text over stale NO REPLY content](https://github.com/openclaw/openclaw/pull/33982)

4329. [fix\(telegram\): remove replyToId from block reply dedup key](https://github.com/openclaw/openclaw/pull/34676)

4330. [fix\(agents\): include exec tool in loop detection repeat hash](https://github.com/openclaw/openclaw/pull/34687)

4331. [fix\(gateway\): resolve provider-scoped model shorthand in sessions.patch](https://github.com/openclaw/openclaw/pull/34688)

4332. [fix\(auto-reply\): deliver buffered content on force-flush after block reply timeout](https://github.com/openclaw/openclaw/pull/34691)

4333. [fix\(agents\): resolve symlinks before bootstrap file boundary check](https://github.com/openclaw/openclaw/pull/34698)

4334. [fix\(telegram\): always apply final text in preview edits, bypassing regressive skip](https://github.com/openclaw/openclaw/pull/34699)

4335. [fix\(plugins\): deduplicate plugin registrations to suppress upgrade warning](https://github.com/openclaw/openclaw/pull/34701)

4336. [fix\(web\): allow WhatsApp group messages when sender E164 cannot be resolved](https://github.com/openclaw/openclaw/pull/34706)

4337. [fix\(telegram\): send fallback when reasoning-only reply is suppressed](https://github.com/openclaw/openclaw/pull/34719)

4338. [fix\(agents\): make reasoning.summary injection configurable for OAuth users](https://github.com/openclaw/openclaw/pull/34725)

4339. [fix\(gateway\): trust webchat surface for command authorization](https://github.com/openclaw/openclaw/pull/34743)

4340. [fix\(agents\): instruct model to use current tool list over conversation history](https://github.com/openclaw/openclaw/pull/34750)

4341. [fix\(heartbeat\): allow requestHeartbeatNow to target channel sessions](https://github.com/openclaw/openclaw/pull/34753)

4342. [fix\(cli\): spawn detached restart script before refreshing service env](https://github.com/openclaw/openclaw/pull/34760)

4343. [fix\(agents\): treat HTTP 500 as failover-eligible server error](https://github.com/openclaw/openclaw/pull/35139)

4344. [fix\(cli\): let --ask off override config default in nodes run](https://github.com/openclaw/openclaw/pull/35149)

4345. [feat\(cli\): include commit SHA in -v/--version output](https://github.com/openclaw/openclaw/pull/35153)

4346. [feat\(gateway\): expose staleEventThresholdMs in health monitor config](https://github.com/openclaw/openclaw/pull/35175)

4347. [fix\(session\): flush followup queue on /new and /reset commands](https://github.com/openclaw/openclaw/pull/35191)

4348. [fix\(infra\): add TTL expiry and retryCount guards to delivery queue](https://github.com/openclaw/openclaw/pull/35301)

4349. [fix\(gateway\): suppress transient TLS/undici uncaught exceptions](https://github.com/openclaw/openclaw/pull/35311)

4350. [fix\(agents\): inject cross-turn separator into deltaBuffer for block streaming](https://github.com/openclaw/openclaw/pull/35332)

4351. [fix\(skills\): reject empty name and description in quick validate](https://github.com/openclaw/openclaw/pull/35342)

4352. [fix\(agents\): guard openai-ws parsers against malformed content entries](https://github.com/openclaw/openclaw/pull/35353)

4353. [fix\(cli\): include commit SHA in -v/--version output for local builds](https://github.com/openclaw/openclaw/pull/35360)

4354. [fix\(agents\): use correct Ollama thinking field name instead of reasoning](https://github.com/openclaw/openclaw/pull/35384)

4355. [fix\(telegram\): deduplicate skill commands in bot menu](https://github.com/openclaw/openclaw/pull/35386)

4356. [fix\(gateway\): scope notifications.changed heartbeat wake like exec events](https://github.com/openclaw/openclaw/pull/35390)

4357. [fix\(gateway\): support non-standard protocol origins in allowedOrigins check](https://github.com/openclaw/openclaw/pull/35396)

4358. [fix\(channels\): add null guards to Discord, Telegram, and Slack iterations](https://github.com/openclaw/openclaw/pull/35410)

4359. [fix\(infra\): forward build-arg variables in setup-podman.sh](https://github.com/openclaw/openclaw/pull/35411)

4360. [fix\(security\): reduce API key exposure in maskApiKey from 16 to 8 chars](https://github.com/openclaw/openclaw/pull/35425)

4361. [fix\(infra,security\): add defensive guards for JSON.parse and parseInt](https://github.com/openclaw/openclaw/pull/35431)

4362. [fix\(canvas-host,agents\): guard decodeURIComponent against malformed percent sequences](https://github.com/openclaw/openclaw/pull/35442)

4363. [fix\(cli,discord,config\): guard new URL\(\) and escape RegExp user input](https://github.com/openclaw/openclaw/pull/35449)

4364. [fix\(utils,agents\): guard NaN debounce loop and coerce Gemini error to string](https://github.com/openclaw/openclaw/pull/35455)

4365. [fix\(agents\): guard context pruning estimator and minimax image tool against malformed content](https://github.com/openclaw/openclaw/pull/35461)

4366. [fix\(cron\): add typeof string guards before .trim\(\) on parsed data](https://github.com/openclaw/openclaw/pull/35465)

4367. [fix\(line,imessage,signal\): add typeof string guards on channel external data](https://github.com/openclaw/openclaw/pull/35468)

4368. [fix\(agents,gateway\): guard Math.max/Math.floor against NaN timeout values](https://github.com/openclaw/openclaw/pull/35473)

4369. [fix\(auto-reply,gateway\): guard for-of loops on optional array fields](https://github.com/openclaw/openclaw/pull/35482)

4370. [fix\(signal\): add typeof string guards before .trim\(\) in reactions and monitor](https://github.com/openclaw/openclaw/pull/35490)

4371. [feat\(agents\): guard read tool against binary document formats](https://github.com/openclaw/openclaw/pull/35494)

4372. [fix\(gateway\): make channel stale-event threshold configurable](https://github.com/openclaw/openclaw/pull/35499)

4373. [feat\(gateway\): log model API request/response timing and size](https://github.com/openclaw/openclaw/pull/35513)

4374. [feat\(agents\): add optional model attribution suffix to responses](https://github.com/openclaw/openclaw/pull/35519)

4375. [feat\(agents\): expand reminder-guard phrase detection for CN + EN variants](https://github.com/openclaw/openclaw/pull/35526)

4376. [feat\(memory\): configurable slug generation model and timestamp mode](https://github.com/openclaw/openclaw/pull/35537)

4377. [feat\(agents\): add google-antigravity forward-compat for gemini-3.1 models](https://github.com/openclaw/openclaw/pull/35561)

4378. [fix\(whatsapp\): return actionable allowFrom policy error instead of generic E.164 hint](https://github.com/openclaw/openclaw/pull/35590)

4379. [fix\(infra,security\): wrap unguarded JSON.parse calls in try-catch](https://github.com/openclaw/openclaw/pull/35594)

4380. [fix\(signal,channels\): add .catch\(\) to void promise chains to prevent unhandled rejections](https://github.com/openclaw/openclaw/pull/35600)

4381. [fix\(acp,agents,gateway\): validate Date before calling toISOString\(\)](https://github.com/openclaw/openclaw/pull/35604)

4382. [fix\(gateway,auto-reply\): guard toolUsage.tools iteration and fix indexOf semantics in status log tail](https://github.com/openclaw/openclaw/pull/35612)

4383. [fix\(tui\): skip history reload on final event with renderable content](https://github.com/openclaw/openclaw/pull/35618)

4384. [fix\(memory-lancedb\): guard parseInt result for CLI search limit](https://github.com/openclaw/openclaw/pull/35622)

4385. [fix\(feishu\): wrap URL parsing in try-catch for docx media filename resolution](https://github.com/openclaw/openclaw/pull/35633)

4386. [fix\(feishu\): pass threadId as replyInThread in outbound adapter](https://github.com/openclaw/openclaw/pull/35638)

4387. [fix\(canvas,matrix\): guard decodeURIComponent against malformed percent-encoding](https://github.com/openclaw/openclaw/pull/35644)

4388. [fix\(gateway\): unref tick-watch interval so CLI commands can exit](https://github.com/openclaw/openclaw/pull/35645)

4389. [fix\(zalo,voice-call\): add response.ok check and host header fallback](https://github.com/openclaw/openclaw/pull/35654)

4390. [fix\(llm-task\): add type field to input and schema parameter definitions](https://github.com/openclaw/openclaw/pull/35660)

4391. [feat\(telegram\): include forum topic name in inbound metadata](https://github.com/openclaw/openclaw/pull/36916)

4392. [feat\(whatsapp\): add configurable retry policy for outbound message sends](https://github.com/openclaw/openclaw/pull/36927)

4393. [fix\(routing\): add channel+account pre-index to eliminate O\(n\) binding scan](https://github.com/openclaw/openclaw/pull/36931)

4394. [feat\(agents\): add per-message context utilization footer for messaging channels](https://github.com/openclaw/openclaw/pull/36937)

4395. [fix\(ui\): clear stuck reading indicator on mismatched-runId final event](https://github.com/openclaw/openclaw/pull/36943)

4396. [fix\(daemon\): handle systemctl is-enabled not-found status from stdout on WSL2](https://github.com/openclaw/openclaw/pull/36955)

4397. [fix\(gateway\): guard against undefined channelAccounts in health monitor](https://github.com/openclaw/openclaw/pull/37173)

4398. [fix\(feishu\): add 30s HTTP timeout to Feishu API client](https://github.com/openclaw/openclaw/pull/37176)

4399. [fix\(docs\): add missing SSL/Xfinity section to troubleshooting page](https://github.com/openclaw/openclaw/pull/37186)

4400. [fix\(agents\): strip duplicate /v1beta from Gemini PDF URL](https://github.com/openclaw/openclaw/pull/37190)

4401. [fix\(discord\): drop guild messages when requireMention true but botId is unresolved](https://github.com/openclaw/openclaw/pull/37193)

4402. [fix\(line\): enforce requireMention gating for LINE group messages](https://github.com/openclaw/openclaw/pull/37194)

4403. [fix\(gateway\): resolve control-ui inbound channel as webchat](https://github.com/openclaw/openclaw/pull/37196)

4404. [fix\(agents\): show all configured agents when allowAgents is unset](https://github.com/openclaw/openclaw/pull/37197)

4405. [fix\(agents\): default authHeader true for anthropic-messages custom providers](https://github.com/openclaw/openclaw/pull/37203)

4406. [fix\(agents\): remove volatile reasoning/thinking state from system prompt](https://github.com/openclaw/openclaw/pull/37204)

4407. [fix\(cron\): restrict cron file permissions to 0o600/0o700](https://github.com/openclaw/openclaw/pull/37332)

4408. [fix\(security\): classify localized Windows SYSTEM names as trusted](https://github.com/openclaw/openclaw/pull/37335)

4409. [fix\(telegram\): compare full provider/model ref in model picker checkmark](https://github.com/openclaw/openclaw/pull/37343)

4410. [fix\(plugins\): suppress duplicate warning for same-version plugins](https://github.com/openclaw/openclaw/pull/37346)

4411. [fix\(agents\): detect OpenRouter API key in Perplexity Search and return clear error](https://github.com/openclaw/openclaw/pull/37363)

4412. [fix\(cli\): resolve version for openclaw-cli package and skip dev placeholder](https://github.com/openclaw/openclaw/pull/37373)

4413. [fix\(discord\): catch synchronous disconnect error during abort](https://github.com/openclaw/openclaw/pull/37376)

4414. [fix\(config\): prefer config baseUrl over stale models.json in merge mode](https://github.com/openclaw/openclaw/pull/37402)

4415. [fix\(infra\): pass OPENCLAW DOCKER APT PACKAGES build-arg in setup-podman.sh](https://github.com/openclaw/openclaw/pull/37421)

4416. [fix\(gateway\): skip stale-socket check when no events have ever been received](https://github.com/openclaw/openclaw/pull/37424)

4417. [fix\(ui\): reduce chat auto-scroll threshold to prevent override during streaming](https://github.com/openclaw/openclaw/pull/37511)

4418. [fix\(infra\): classify Telegram 400 errors as permanent in delivery recovery](https://github.com/openclaw/openclaw/pull/37514)

4419. [fix\(security\): include Gemini, Grok, Kimi, and OpenRouter in web search key audit](https://github.com/openclaw/openclaw/pull/37554)

4420. [fix\(agents\): guard isTextBlock against malformed content blocks without text property](https://github.com/openclaw/openclaw/pull/37555)

4421. [fix\(security\): extend Unicode homoglyph map for marker spoofing prevention](https://github.com/openclaw/openclaw/pull/37557)

4422. [fix\(security\): handle localized Windows SYSTEM names in ACL audit](https://github.com/openclaw/openclaw/pull/37562)

4423. [fix\(discord\): reject null placeholder responses in media fetch](https://github.com/openclaw/openclaw/pull/37569)

4424. [fix\(discord\): check commands.allowFrom in slash command handler](https://github.com/openclaw/openclaw/pull/37577)

4425. [fix\(gateway\): prevent control-ui messages from inheriting external channel metadata](https://github.com/openclaw/openclaw/pull/37587)

4426. [fix\(agents\): prevent bundled skills from escaping sandbox path guard](https://github.com/openclaw/openclaw/pull/37599)

4427. [fix\(config\): honour explicit contextWindow/maxTokens overrides for Ollama](https://github.com/openclaw/openclaw/pull/37606)

4428. [feat\(cron\): support "default" as special model value for runtime resolution](https://github.com/openclaw/openclaw/pull/37871)

4429. [fix\(sandbox\): redirect root-level lock files to tmpdir to avoid EROFS](https://github.com/openclaw/openclaw/pull/37880)

4430. [feat\(hooks\): extend internal hooks to support cron lifecycle events](https://github.com/openclaw/openclaw/pull/37881)

4431. [feat\(hooks\): add agent:turn:end internal hook event](https://github.com/openclaw/openclaw/pull/37884)

4432. [fix\(gateway\): bypass streaming throttle when character growth exceeds threshold](https://github.com/openclaw/openclaw/pull/37896)

4433. [fix\(discord\): add early message-ID deduplication to prevent duplicate replies](https://github.com/openclaw/openclaw/pull/37897)

4434. [fix\(auto-reply\): preserve session text when message tool sends only media](https://github.com/openclaw/openclaw/pull/37900)

4435. [fix\(agents\): inline Session Startup section into bare session reset prompt](https://github.com/openclaw/openclaw/pull/37901)

4436. [fix\(discord\): deduplicate inbound messages by message ID](https://github.com/openclaw/openclaw/pull/37905)

4437. [fix\(agents\): re-sanitize tool pairing after orphaned user message removal](https://github.com/openclaw/openclaw/pull/37916)

4438. [fix\(logging\): rotate rolling log file on date change without restart](https://github.com/openclaw/openclaw/pull/37934)

4439. [fix\(gateway\): truncate mDNS labels to prevent 63-byte DNS limit crash](https://github.com/openclaw/openclaw/pull/37935)

4440. [fix\(whatsapp\): thread mediaLocalRoots through gateway delivery path](https://github.com/openclaw/openclaw/pull/37936)

4441. [fix\(gateway\): allow hardlinked control-ui files for pnpm installs](https://github.com/openclaw/openclaw/pull/37942)

4442. [fix\(cli\): guard against undefined schedule and payload in cron list/run](https://github.com/openclaw/openclaw/pull/37944)

4443. [feat\(agents\): graph-aware cycle detection for sessions send](https://github.com/openclaw/openclaw/pull/37945)

4444. [fix\(channels\): gracefully handle unresolved SecretRefs in token resolution during onboarding](https://github.com/openclaw/openclaw/pull/37954)

4445. [fix\(agents\): let config baseUrl override cached models.json value](https://github.com/openclaw/openclaw/pull/37961)

4446. [fix\(discord\): absorb reconnect stall timeout to prevent full gateway restart](https://github.com/openclaw/openclaw/pull/37969)

4447. [fix\(hooks\): emit command:new/reset hooks on idle/daily session rollovers](https://github.com/openclaw/openclaw/pull/38027)

4448. [fix\(agents\): suppress mutating tool warning when agent recovered in same turn](https://github.com/openclaw/openclaw/pull/38030)

4449. [feat\(gateway\): make stale-socket threshold configurable via channelHealthStaleMinutes](https://github.com/openclaw/openclaw/pull/38036)

4450. [fix\(telegram\): suppress bare Reasoning: prefix leak during Gemini streaming](https://github.com/openclaw/openclaw/pull/38039)

4451. [feat\(agents\): support prompt caching for custom providers using anthropic-messages API](https://github.com/openclaw/openclaw/pull/38046)

4452. [feat\(subagents\): add minRunTimeoutSeconds config to prevent model timeout erosion](https://github.com/openclaw/openclaw/pull/38048)

4453. [fix\(gateway\): use webchat channel for TUI messages to prevent cross-delivery](https://github.com/openclaw/openclaw/pull/38064)

4454. [fix\(agents\): use gpt-5.4 context window for openai-codex forward-compat resolution](https://github.com/openclaw/openclaw/pull/38072)

4455. [fix\(cron\): exclude sandbox from shallow Object.assign to preserve dangerouslyAllow flags](https://github.com/openclaw/openclaw/pull/38081)

4456. [fix\(daemon\): do not throw from isSystemdServiceEnabled when service file is missing](https://github.com/openclaw/openclaw/pull/38085)

4457. [fix\(docs\): add missing SSL/Xfinity troubleshooting section for broken FAQ anchor](https://github.com/openclaw/openclaw/pull/38087)

4458. [fix\(gateway\): block gateway restart from cron job sessions](https://github.com/openclaw/openclaw/pull/38099)

4459. [fix\(agents\): wire authHeader flag to send Bearer token for anthropic-messages providers](https://github.com/openclaw/openclaw/pull/38121)

4460. [fix\(agents\): add gpt-5.4-pro to openai-codex forward-compat resolution](https://github.com/openclaw/openclaw/pull/38128)

4461. [fix\(discord\): apply proxy to outbound REST API calls](https://github.com/openclaw/openclaw/pull/38129)

4462. [fix\(slack\): treat not allowed token type as non-recoverable auth error](https://github.com/openclaw/openclaw/pull/38132)

4463. [fix\(cron\): persist cron state before gateway shutdown](https://github.com/openclaw/openclaw/pull/38137)

4464. [fix\(gateway\): fail fast when persisted auth mode conflicts with runtime resolution](https://github.com/openclaw/openclaw/pull/38143)

4465. [fix\(ui\): append usage footer to CC Chat agent replies](https://github.com/openclaw/openclaw/pull/38144)

4466. [fix\(agents\): strip parallel tool calls for models that reject it](https://github.com/openclaw/openclaw/pull/38148)

4467. [fix\(cron\): use per-attempt abort controller so model fallback chain survives timeout](https://github.com/openclaw/openclaw/pull/38149)

4468. [fix\(slack\): disable Bolt auto-reconnect to prevent retry storm](https://github.com/openclaw/openclaw/pull/38153)

4469. [fix\(sandbox\): keep workspaceAccess none workspaces writable](https://github.com/openclaw/openclaw/pull/38154)

4470. [fix\(agents\): add cross-turn dedup cache to prevent duplicate messages after compaction](https://github.com/openclaw/openclaw/pull/38157)

4471. [fix\(matrix\): add allowPrivateNetwork config for private homeservers](https://github.com/openclaw/openclaw/pull/38159)

4472. [fix\(matrix\): allowlist configured homeserver hostname in SSRF guard](https://github.com/openclaw/openclaw/pull/38163)

4473. [fix\(tools\): surface detailed error diagnostics for web search fetch failures](https://github.com/openclaw/openclaw/pull/38177)

4474. [fix\(tools\): surface detailed error cause in web search fetch failures](https://github.com/openclaw/openclaw/pull/38180)

4475. [feat\(agents\): support per-agent thinkingDefault configuration](https://github.com/openclaw/openclaw/pull/38200)

4476. [Added delete modal to delete agents](https://github.com/openclaw/openclaw/pull/37305)

4477. [feat\(config\): support per-agent thinkingDefault configuration](https://github.com/openclaw/openclaw/pull/38203)

4478. [fix\(gateway\): filter delivery-mirror transcript entries from chat.history](https://github.com/openclaw/openclaw/pull/38210)

4479. [fix\(process\): use globalThis to deduplicate command-queue lanes Map](https://github.com/openclaw/openclaw/pull/38211)

4480. [fix\(telegram\): suppress bare Reasoning: prefix leak in draft streaming](https://github.com/openclaw/openclaw/pull/38214)

4481. [fix\(agents\): clear mutating tool error when same tool name recovers in same turn](https://github.com/openclaw/openclaw/pull/38220)

4482. [fix\(agents\): honor explicit cacheRetention for LiteLLM-proxied Anthropic models](https://github.com/openclaw/openclaw/pull/38221)

4483. [fix\(exec\): bash script allowlist - complete fix for write AND read sides \( 35024\)](https://github.com/openclaw/openclaw/pull/35948)

4484. [fix: improve error messages when read tool encounters directories](https://github.com/openclaw/openclaw/pull/33319)

4485. [\[Bug\]: cacheRetention ignored for LiteLLM-proxied Anthropic models](https://github.com/openclaw/openclaw/issues/37966)

4486. [\[Bug\]: Cron isolated sessions lose sandbox.docker.dangerouslyAllow flags due to shallow Object.assign on agents.defaults](https://github.com/openclaw/openclaw/issues/38067)

4487. [\[Bug\]: Matrix cannot connect to private server](https://github.com/openclaw/openclaw/issues/38126)

4488. [Cron Job Model Should Support default as Special Value for Runtime Resolution](https://github.com/openclaw/openclaw/issues/37843)

4489. [Security: align doctor-system-owner Discord token detection with runtime security checks](https://github.com/openclaw/openclaw/issues/36550)

4490. [Security: make cron webhook destination rejection explicit \(no silent disable\)](https://github.com/openclaw/openclaw/issues/36551)

4491. [Security: harden pairing-store path normalization against traversal](https://github.com/openclaw/openclaw/issues/36552)

4492. [Security: enforce ID-only System Owner authorization paths in Discord](https://github.com/openclaw/openclaw/issues/36549)

4493. [Discord: allowlisted guild cannot keep all channels open when adding per-channel systemPrompt](https://github.com/openclaw/openclaw/issues/34543)

4494. [\[Feature\]: Health monitor stale-socket threshold should be configurable \(gateway.staleEventThresholdMinutes\)](https://github.com/openclaw/openclaw/issues/35532)

4495. [Bug: OPENCLAW SERVICE VERSION in LaunchAgent plist not updated on openclaw update \(macOS\)](https://github.com/openclaw/openclaw/issues/34901)

4496. [fix\(cron\): payload.fallbacks not persisted via cron.update API](https://github.com/openclaw/openclaw/issues/36263)

4497. [Bug: openai-responses custom providers can drop effective tool choice on streamSimple path \(no tool calls\)](https://github.com/openclaw/openclaw/issues/36057)

4498. [Config migration issue: Invalid keys from v2026.3.2 cause gateway startup failure in v2026.3.3](https://github.com/openclaw/openclaw/issues/35957)

4499. [fix\(feishu\): check response.ok before parsing streaming card token response](https://github.com/openclaw/openclaw/pull/35706)

4500. [Bug: deltaBuffer missing cross-turn separator causes text concatenation in streaming UI](https://github.com/openclaw/openclaw/issues/35308)

4501. [loopDetection does not catch repeated exec tool calls](https://github.com/openclaw/openclaw/issues/34574)

4502. [Matrix extension: accountId not threaded through action dispatch — all messages route through fallback account](https://github.com/openclaw/openclaw/issues/34616)

4503. [\[Feature\]: Add unfurl links / unfurl media control for Slack channel](https://github.com/openclaw/openclaw/issues/34512)

4504. [v2026.3.2: Control UI rejects explicit localhost origins in Docker bind lan unless wildcard/fallback enabled](https://github.com/openclaw/openclaw/issues/33442)

4505. [fix\(gateway\): add connection settle grace period to health monitor](https://github.com/openclaw/openclaw/pull/31796)

4506. [fix\(discord\): shard message queue by channel to avoid cross-channel blocking](https://github.com/openclaw/openclaw/pull/31886)

4507. [fix\(feishu\): correct invalid scope name in permission grant URL](https://github.com/openclaw/openclaw/pull/31943)

4508. [\[Bug\]: Sandbox setupCommand array joined without newline separators, causing shell syntax errors](https://github.com/openclaw/openclaw/issues/31932)

4509. [AI agents ignore envHelp.howToGet and generate wrong setup instructions from training data](https://github.com/openclaw/openclaw/issues/30681)

4510. [Subagent spawn fails with pairing required when gateway TLS is enabled \(Docker\)](https://github.com/openclaw/openclaw/issues/30740)

4511. [\[Bug\]: Session I/O tools lost in Telegram DM after tool errors — Tool not found while gateway and service are healthy](https://github.com/openclaw/openclaw/issues/30723)

4512. [\[Bug\]: Telegram plug in not working](https://github.com/openclaw/openclaw/issues/30165)

4513. [Discord Components V2: Select menus fail — wildcard registration collision in Carbon ComponentHandler](https://github.com/openclaw/openclaw/issues/29229)

4514. [\[Bug\]: Bootstrap files in agentDir are silently ignored — only workspace directory files are injected into system prompt](https://github.com/openclaw/openclaw/issues/29387)

4515. [bug: existing bind lan installs crash-loop after upgrade to v2026.2.26 \(missing controlUi.allowedOrigins migration\)](https://github.com/openclaw/openclaw/issues/29385)

4516. [\[Bug\]: Post-compaction audit message references non-existent file WORKFLOW AUTO.md](https://github.com/openclaw/openclaw/issues/29243)

4517. [\[Bug\]: run error: 400 'str object' has no attribute 'items'](https://github.com/openclaw/openclaw/issues/28516)

4518. [fix: disable rejectHardlinks for pnpm-installed plugin manifests](https://github.com/openclaw/openclaw/pull/28527)

4519. [\[Feature\]: Expose allowRfc2544BenchmarkRange in tools.web.fetch config for Surge/Clash fake-IP compatibility](https://github.com/openclaw/openclaw/issues/27597)

4520. [fix: restore nested SKILL.md watching on chokidar v4 \( 27404\)](https://github.com/openclaw/openclaw/pull/27511)

4521. [fix: avoid Telegram command sync crash loops on overflow \( 27456\)](https://github.com/openclaw/openclaw/pull/27512)

4522. [Custom provider headers not propagated to model objects \(buildInlineProviderModels missing headers\)](https://github.com/openclaw/openclaw/issues/15682)

4523. [fix\(telegram\): allow inline button callbacks in groups with open policy](https://github.com/openclaw/openclaw/pull/27365)

4524. [\[Bug\]: tools.web.search.provider: "tavily" not supported in Docker image 2026.2.17 despite PR 11978](https://github.com/openclaw/openclaw/issues/26808)

4525. [SSH transport security check rejects connection before tunnel is established](https://github.com/openclaw/openclaw/issues/26250)

4526. [\[Bug\]: GCP and Docker Deployment Fails](https://github.com/openclaw/openclaw/issues/26154)

4527. [fix\(browser\): accept raw gateway token as fallback in extension relay auth](https://github.com/openclaw/openclaw/pull/25033)

4528. [feat\(ui\): add Simplified Chinese \(zh-CN\) i18n support for Dashboard](https://github.com/openclaw/openclaw/pull/23241)

4529. [fix\(gateway\): strip inbound metadata in chat history sanitization](https://github.com/openclaw/openclaw/pull/23312)

4530. [fix: move @discordjs/opus to optionalDependencies](https://github.com/openclaw/openclaw/pull/23173)

4531. [\[Bug\]: WhatsApp LID format breaks implicit mention detection on reply-to-bot in groups \(FIX mentioned in addtl info\)](https://github.com/openclaw/openclaw/issues/23029)

4532. [fix\(tui\): refresh sender TUI on push notification](https://github.com/openclaw/openclaw/pull/37624)

4533. [fix\(feishu\): handle SecretRef objects in appId health check](https://github.com/openclaw/openclaw/pull/37870)

4534. [fix: Security Roadmap: Protecting API Keys from Agent Access](https://github.com/openclaw/openclaw/pull/38060)

4535. [fix\(tui\): reload history after silent local finals](https://github.com/openclaw/openclaw/pull/33980)

4536. [fix: \[Feature\]: openclaw sessions switch-model — bulk-update model across sessions \( 35246\)](https://github.com/openclaw/openclaw/pull/35268)

4537. [fix: Auto-next chain can commit STARTED without verifiable spawned session, causing phantom-active stall \( 35248\)](https://github.com/openclaw/openclaw/pull/35273)

4538. [fix: \[Bug\]: After update to the latest version of OpenClaw \(Cannot enable Browser - Google Chrome\) \( 35249\)](https://github.com/openclaw/openclaw/pull/35292)

4539. [fix: Bug: Delivery queue messages retry infinitely with no expiry or dead-letter mechanism \( 35250\)](https://github.com/openclaw/openclaw/pull/35299)

4540. [fix: Bug: Queued messages expose raw metadata \(sender id, message id\) to LLM when session history is empty \( 35251\)](https://github.com/openclaw/openclaw/pull/35305)

4541. [fix: Bug: YAML skill name as bare number causes TypeError in skill discovery \(name.startsWith is not a function\) \( 35...](https://github.com/openclaw/openclaw/pull/35314)

4542. [fix: Bug: Feishu cross-app open id causes silent message delivery failure \(no user-facing error\) \( 35253\)](https://github.com/openclaw/openclaw/pull/35323)

4543. [fix: \[Bug\]: TUI messages routed to Discord DM instead of TUI \( 35254\)](https://github.com/openclaw/openclaw/pull/35333)

4544. [fix: Gateway crash: Uncaught TypeError in undici TLS setSession during sub-agent failover storm \( 35257\)](https://github.com/openclaw/openclaw/pull/35337)

4545. [fix: \[Feature Request\] Support /v1/responses API Format as Client \( 35262\)](https://github.com/openclaw/openclaw/pull/35349)

4546. [fix: \[BUG\] Sub-agents cannot access shared skills from ~/.openclaw/skills despite official documentation stating they...](https://github.com/openclaw/openclaw/pull/35354)

4547. [fix: Bug: google-gemini-cli provider model catalog outdated \(missing gemini-2.5-flash-lite; deprecated 2.0 models sti...](https://github.com/openclaw/openclaw/pull/35358)

4548. [fix: \[Bug\]: feishu：receive events or callbacks through persistent connection only available in self-build & Feishu ap...](https://github.com/openclaw/openclaw/pull/35367)

4549. [fix: openclaw-tui: Messages displaying twice in terminal UI \( 35277\)](https://github.com/openclaw/openclaw/pull/35376)

4550. [fix: openclaw-tui: Messages displaying twice in terminal UI \( 35278\)](https://github.com/openclaw/openclaw/pull/35381)

4551. [fix: \[Bug\] Gateway restart causes Telegram group sessions to reset instead of restoring from sessions.json \( 35283\)](https://github.com/openclaw/openclaw/pull/35412)

4552. [fix: Telegram skill commands registered multiple times \( 2, 3 suffixes\) \( 35285\)](https://github.com/openclaw/openclaw/pull/35417)

4553. [fix: UX: no feedback during context auto-compaction \(10-30s freeze\) \( 35545\)](https://github.com/openclaw/openclaw/pull/35555)

4554. [fix: message:sent internal hook never fires for direct agent responses \( 35557\)](https://github.com/openclaw/openclaw/pull/35566)

4555. [fix: Doctor injects orphan top-level keys into multi-account telegram config on every CLI command \( 35560\)](https://github.com/openclaw/openclaw/pull/35587)

4556. [fix: openai-codex provider: pipe-delimited tool call IDs written to transcript break Codex API validation \( 35528\)](https://github.com/openclaw/openclaw/pull/35593)

4557. [fix: \[Bug\] Discord agentComponents config rejected by strict Zod schema \( 35564\)](https://github.com/openclaw/openclaw/pull/35606)

4558. [fix: Failed delivery notifications leak into group chats \(Telegram\) \( 35655\)](https://github.com/openclaw/openclaw/pull/35657)

4559. [fix: \[Bug\]: Feishu logs refresh frequently \( 35656\)](https://github.com/openclaw/openclaw/pull/35664)

4560. [fix: Matrix: Agents unable to send files \( 35686\)](https://github.com/openclaw/openclaw/pull/35695)

4561. [fix: \[Bug\]: Matrix channel fails to attach files from agent workspace \(Local media path is not under an allowed direc...](https://github.com/openclaw/openclaw/pull/35723)

4562. [fix: \[Bug\]: Homebrew version shows "dev" - requires OPENCLAW VERSION env var \( 35768\)](https://github.com/openclaw/openclaw/pull/35772)

4563. [fix: Out of memory: Process killed with no error message \( 35773\)](https://github.com/openclaw/openclaw/pull/35781)

4564. [fix: BlueBubbles: debounce flush crashes on null text \(.trim\(\) on null\) \( 35777\)](https://github.com/openclaw/openclaw/pull/35786)

4565. [fix: \[Bug\]: Windows node onboarding: no --token flag, config overwritten on restart, confusing devices/nodes split \(...](https://github.com/openclaw/openclaw/pull/35806)

4566. [CI: add Barnacle r: too-many-prs guard](https://github.com/openclaw/openclaw/pull/38205)

4567. [\[Bug\]: Auto-created agent dirs ignore OPENCLAW STATE DIR, fallback to ~/.openclaw/agents/](https://github.com/openclaw/openclaw/issues/37457)

4568. [\[Security\]: Fix potential security risk allowing the attacker to inject malicious instructions in src/security/extern...](https://github.com/openclaw/openclaw/pull/34954)

4569. [fix\(security\): classify Russian SYSTEM account as trusted](https://github.com/openclaw/openclaw/pull/36474)

4570. [Fix\(security-hardening\): Security/Media: Strip credential headers on cross-origin redirect in media downloads](https://github.com/openclaw/openclaw/pull/36004)

4571. [Security: Comprehensive security audit fixes \(Discord System Owner bypass, webhook SSRF, path traversal, memory error...](https://github.com/openclaw/openclaw/pull/32345)

4572. [BUG: Subagent sessions inject ALL workspace files instead of AGENTS.md + TOOLS.md only](https://github.com/openclaw/openclaw/issues/29363)

4573. [Unable to spawn subagents from telegram sessions.](https://github.com/openclaw/openclaw/issues/35039)

4574. [fix\(agents\): treat llama.cpp n keep n ctx startup errors as local context too-small](https://github.com/openclaw/openclaw/pull/32729)

4575. [Refactor notification logic and improve logging](https://github.com/openclaw/openclaw/pull/38172)

4576. [container builds: opt-in extension deps via OPENCLAW EXTENSIONS build arg](https://github.com/openclaw/openclaw/pull/32223)

4577. [codex-cli/gpt-5.4 fails in embedded/helper paths while openai-codex/gpt-5.4 works](https://github.com/openclaw/openclaw/issues/38212)

4578. [fix\(gateway\): keep probe routes reachable with root-mounted control ui](https://github.com/openclaw/openclaw/pull/38199)

4579. [docs\(docker\): add DinD sidecar guide for sandbox in Docker-in-Docker …](https://github.com/openclaw/openclaw/pull/38086)

4580. [feat\(docker\): add docker-compose.dind.yml overlay for DinD sandbox](https://github.com/openclaw/openclaw/pull/38088)

4581. [Gateway: follow up HEIC input image handling](https://github.com/openclaw/openclaw/pull/38146)

4582. [cron: support human-readable at with optional tz](https://github.com/openclaw/openclaw/pull/38165)

4583. [Telegram/Discord: honor outbound mediaMaxMb uploads](https://github.com/openclaw/openclaw/pull/38065)

4584. [Gateway: normalize HEIC input image sources](https://github.com/openclaw/openclaw/pull/38122)

4585. [fix\(mattermost\): bind interaction callbacks to channel and post context](https://github.com/openclaw/openclaw/pull/38057)

4586. [fix\(auto-reply\): fix model resolution](https://github.com/openclaw/openclaw/pull/37728)

4587. [Infra: require explicit opt-in for prerelease npm installs](https://github.com/openclaw/openclaw/pull/38117)

4588. [\[Bug\]: Node host cannot pair: "pairing required" while "openclaw nodes pending" is always empty \(Oracle Cloud Ubuntu\)](https://github.com/openclaw/openclaw/issues/38124)

4589. [WhatsApp: honor outbound mediaMaxMb](https://github.com/openclaw/openclaw/pull/38097)

4590. [models list --all omits config-injected models from models.providers](https://github.com/openclaw/openclaw/issues/37635)

4591. [RFC: treat models.providers-injected models as first-class forward-compat models](https://github.com/openclaw/openclaw/issues/37804)

4592. [Feature: Seamless session continuity across gateway restarts \(client reconnect + thread resume\)](https://github.com/openclaw/openclaw/issues/38078)

4593. [fix\(skill-creator\): make .skill package file order deterministic](https://github.com/openclaw/openclaw/pull/38071)

4594. [Skills/nano-banana-pro: clarify MEDIA token comment](https://github.com/openclaw/openclaw/pull/38063)

4595. [Security: 5 HIGH CVEs in transitive dependencies \(minimatch, tar\)](https://github.com/openclaw/openclaw/issues/22428)

4596. [Proposal: Establish SECURITY.md and coordinated vulnerability disclosure workflow](https://github.com/openclaw/openclaw/issues/13240)

4597. [\[critical\] \[Security\] SQL Injection Vulnerability in /api/metrics/database endpoint](https://github.com/openclaw/openclaw/issues/29951)

4598. [feat\(models auth\): allow --profile-id for provider login](https://github.com/openclaw/openclaw/pull/26989)

4599. [feat: CLI flags, config overlays, and MagicForm channel plugin](https://github.com/openclaw/openclaw/pull/37964)

4600. [fix\(agents\): drop thinking blocks for all non-Anthropic providers](https://github.com/openclaw/openclaw/pull/37407)

4601. [fix\(feishu\): skip debounce for group @Bot command messages](https://github.com/openclaw/openclaw/pull/32728)

4602. [fix\(session\): tighten direct-session webchat routing matching](https://github.com/openclaw/openclaw/pull/37867)

4603. [fix\(shared\): extract text from stringified content block arrays \( 29028\)](https://github.com/openclaw/openclaw/pull/29050)

4604. [feishu-plugin-onboard doctor --fix disables most stock plugins \(OpenClaw 2026.3.2\)](https://github.com/openclaw/openclaw/issues/37857)

4605. [feature\(context\): extend plugin system to support custom context management](https://github.com/openclaw/openclaw/pull/22201)

4606. [fix\(agents\): classify overloaded failures separately](https://github.com/openclaw/openclaw/pull/37817)

4607. [fix\(agents\): clear message tool error on retry with corrected media path](https://github.com/openclaw/openclaw/pull/37456)

4608. [\[Bug\]: macOS Desktop app starts but window is not visible \(v2026.3.2\)](https://github.com/openclaw/openclaw/issues/34230)

4609. [config: warn on ineffective gateway.nodes.denyCommands](https://github.com/openclaw/openclaw/pull/30066)

4610. [security\(gateway\): audit logging + model allowlist enforcement](https://github.com/openclaw/openclaw/pull/21051)

4611. [Codex/ops macos wrappers](https://github.com/openclaw/openclaw/pull/37755)

4612. [fix\(tools\): replace original param name with alias in required array for Claude compat patch](https://github.com/openclaw/openclaw/pull/37677)

4613. [fix\(discord\): prevent channel reconnect timeout from triggering gatew…](https://github.com/openclaw/openclaw/pull/37745)

4614. [fix: wire message sending plugin hook into all channel reply dispatchers](https://github.com/openclaw/openclaw/pull/26921)

4615. [\[Feature\]: Sandboxed skill functions for remote heartbeat instructions](https://github.com/openclaw/openclaw/issues/37746)

4616. [fix\(tui\): show context bar during thinking/waiting states](https://github.com/openclaw/openclaw/pull/25770)

4617. [fix\(tui\): treat empty session keys as matching current session](https://github.com/openclaw/openclaw/pull/37669)

4618. [feat\(ui\): add browser-side offline speech-to-text \(STT\) using Vosk Wasm](https://github.com/openclaw/openclaw/pull/37708)

4619. [unclosed tags silently drop entire response on all channels](https://github.com/openclaw/openclaw/issues/37696)

4620. [docs\(fly\): clarify gateway token setup and pairing flow](https://github.com/openclaw/openclaw/pull/37678)

4621. [fix\(agents\): re-run tool use/tool result pairing repair after late me…](https://github.com/openclaw/openclaw/pull/37671)

4622. [fix\(mattermost\): allow reachable interaction callback URLs](https://github.com/openclaw/openclaw/pull/37543)

4623. [\[Bug\]: docker.env not injected at container creation time](https://github.com/openclaw/openclaw/issues/17923)

4624. [fix\(gateway\): surgical proxy-aware origin validation 🤖](https://github.com/openclaw/openclaw/pull/35109)

4625. [feat\(webchat\): enhance inline tool flow and session sync](https://github.com/openclaw/openclaw/pull/30167)

4626. [Feature request: Add lightweight shell payload type for cron jobs](https://github.com/openclaw/openclaw/issues/37651)

4627. [fix\(errors\): reduce false billing warnings for Anthropic HTTP 402](https://github.com/openclaw/openclaw/pull/30490)

4628. [fix\(slack\): duplicate replies and missing streaming recipient params](https://github.com/openclaw/openclaw/pull/20623)

4629. [feat\(cron\): hierarchical job store — one file per cron job in cron/jobs/ directory](https://github.com/openclaw/openclaw/issues/37630)

4630. [GitHub App can create issues but cannot edit, close, or comment on them](https://github.com/openclaw/openclaw/issues/22289)

4631. [Provider key pools + bucket-aware cooldown/backoff on 429 \(Gemini projects\) to prevent retry storms](https://github.com/openclaw/openclaw/issues/28847)

4632. [\[Feature\]: Native multi-API-key support for OpenRouter provider with load balancing and fallback](https://github.com/openclaw/openclaw/issues/8615)

4633. [feat\(memory\): add Cortex Memory backend support](https://github.com/openclaw/openclaw/pull/37448)

4634. [fix\(whatsapp\): group composing indicator, echo prevention, and presence subscription](https://github.com/openclaw/openclaw/pull/17326)

4635. [browser: support multiple Chrome extension connections to relay](https://github.com/openclaw/openclaw/pull/16689)

4636. [\[Bug\]: openclaw plugins install fails on Windows when Node.js path contains spaces \(e.g. C:\\Program Files\\nodejs \)](https://github.com/openclaw/openclaw/issues/37563)

4637. [fix: properly import ModelProviderConfig type](https://github.com/openclaw/openclaw/pull/37561)

4638. [feat: real-time tool execution progress feedback](https://github.com/openclaw/openclaw/pull/29798)

4639. [feat: enable prompt caching for custom providers using anthropic-mess…](https://github.com/openclaw/openclaw/pull/37418)

4640. [feat\(tts\): expose full OpenAI speech API config options and streaming support](https://github.com/openclaw/openclaw/pull/30796)

4641. [feat\(feishu\): add thinking panel with collapsible reasoning and tool tracking](https://github.com/openclaw/openclaw/pull/37545)

4642. [security: add signed policy guardrails \(fail-closed\)](https://github.com/openclaw/openclaw/pull/24623)

4643. [fix\(net\): allow network config overrides for pinned dispatchers](https://github.com/openclaw/openclaw/pull/27044)

4644. [Add PIC Standard Guard to community plugins](https://github.com/openclaw/openclaw/pull/29928)

4645. [feat\(config\): add per-chat-type model routing \(DM vs Group Chat\)](https://github.com/openclaw/openclaw/pull/36310)

4646. [Update fly volumes create command with app flag](https://github.com/openclaw/openclaw/pull/37475)

4647. [\[Bug\]: Broken anchor link in FAQ — Xfinity SSL troubleshooting reference](https://github.com/openclaw/openclaw/issues/36970)

4648. [fix\(logging\): child loggers inherit parent minLevel; fix tslog level mapping](https://github.com/openclaw/openclaw/pull/29524)

4649. [fix: The fix will allow the redirect link to recognize Chinese charac…](https://github.com/openclaw/openclaw/pull/37453)

4650. [Fix/issue 1749 accounts schema](https://github.com/openclaw/openclaw/pull/33868)

4651. [npm audit: 8 high severity vulnerabilities in 2026.3.1 deps](https://github.com/openclaw/openclaw/issues/37449)

4652. [Gateway: add path-scoped config schema lookup](https://github.com/openclaw/openclaw/pull/37266)

4653. [fix\(ui\): support output text content type in message extractor](https://github.com/openclaw/openclaw/pull/37412)

4654. [scripts: add Matrix device verification workaround](https://github.com/openclaw/openclaw/pull/36861)

4655. [合并](https://github.com/openclaw/openclaw/pull/37370)

4656. [Models: support openai/gpt-5.4 in defaults and validation](https://github.com/openclaw/openclaw/pull/37354)

4657. [memory search intermittently fails with ENOENT during embedding model finalize \(.ipull - .gguf\)](https://github.com/openclaw/openclaw/issues/37361)

4658. [refactor\(gmail\): support batch checking and installing system dependenies](https://github.com/openclaw/openclaw/pull/35480)

4659. [Feature: Multi-agent reply stagger for natural collaboration](https://github.com/openclaw/openclaw/issues/37330)

4660. [Models/OpenAI: fill GPT-5.4 raw registry gaps after 36590](https://github.com/openclaw/openclaw/pull/37228)

4661. [Feature/Safety: enforce hard preflight guardrails for bot-token and target isolation](https://github.com/openclaw/openclaw/issues/37302)

4662. [fix\(web-search\): allow locale variants in search lang schema](https://github.com/openclaw/openclaw/pull/37295)

4663. [fix\(agents\): suppress stale subagent error announce across retries](https://github.com/openclaw/openclaw/pull/26725)

4664. [My openclaw config](https://github.com/openclaw/openclaw/pull/37275)

4665. [Fix: respect original delivery target for Control UI visibility](https://github.com/openclaw/openclaw/pull/36030)

4666. [Skills/nano-banana-pro: support hosted input images](https://github.com/openclaw/openclaw/pull/37247)

4667. [fix\(gateway\): prevent OriginatingChannel bleed on shared main sessions](https://github.com/openclaw/openclaw/pull/33658)

4668. [Fix Control UI duplicate iMessage replies for internal webchat turns](https://github.com/openclaw/openclaw/pull/36151)

4669. [fix\(gateway\): support image url in OpenAI chat completions](https://github.com/openclaw/openclaw/pull/34068)

4670. [fix\(feishu\): classify invalid receive id as permanent delivery error](https://github.com/openclaw/openclaw/pull/35312)

4671. [fix\(bluebubbles\): tolerate unprocessable reactions instead of rejecting with 400](https://github.com/openclaw/openclaw/pull/35914)

4672. [fix\(agents\): pass through explicit effort param to Anthropic output config](https://github.com/openclaw/openclaw/pull/37117)

4673. [secure-by-default: localhost-only defaults, CORS restriction, WS/SSE …](https://github.com/openclaw/openclaw/pull/27391)

4674. [feat: support image attachments in OpenAI chat completions endpoint](https://github.com/openclaw/openclaw/pull/16346)

4675. [\[Bug\]: Control UI /agents Tool Access buttons disabled due to race condition \(configForm null\)](https://github.com/openclaw/openclaw/issues/21297)

4676. [fix\(telegram\): materialize dm draft finals directly](https://github.com/openclaw/openclaw/pull/37229)

4677. [CLI: make read-only SecretRef status flows degrade safely](https://github.com/openclaw/openclaw/pull/37023)

4678. [fix\(slack\): propagate mediaLocalRoots for send actions](https://github.com/openclaw/openclaw/pull/37189)

4679. [fix\(cron\): create job files with secure 0600 permissions \( 35881\)](https://github.com/openclaw/openclaw/pull/35977)

4680. [Fix: enforce private cron store and run-log file permissions](https://github.com/openclaw/openclaw/pull/35984)

4681. [fix\(cron\): write store and run logs with owner-only perms](https://github.com/openclaw/openclaw/pull/35935)

4682. [Models/OpenAI: add GPT-5.4 support](https://github.com/openclaw/openclaw/pull/37183)

4683. [fix\(status\): resolve SecretRef tolerantly in channel token resolution](https://github.com/openclaw/openclaw/pull/34726)

4684. [CLI: resolve exec SecretRefs before security audit in status command](https://github.com/openclaw/openclaw/pull/33695)

4685. [fix\(config\): make status command resilient to unresolved SecretRefs](https://github.com/openclaw/openclaw/pull/33213)

4686. [feat\(models\): add openai-codex gpt-5.4 forward-compat fallback](https://github.com/openclaw/openclaw/pull/36966)

4687. [\[Bug\]: iMessage attachments blocked by path security policy after 2026.2.17 upgrade — regression from 2026.2.15](https://github.com/openclaw/openclaw/issues/20206)

4688. [fix\(gateway\): prefer tailnet rpc target in local tailnet bind](https://github.com/openclaw/openclaw/pull/30618)

4689. [Doctor: warn on implicit heartbeat directPolicy](https://github.com/openclaw/openclaw/pull/36789)

4690. [Plugins: avoid false integrity drift prompts on unpinned updates](https://github.com/openclaw/openclaw/pull/37179)

4691. [fix: pass file metadata to agent when Telegram media download fails](https://github.com/openclaw/openclaw/pull/30024)

4692. [Plugins: clarify registerHttpHandler migration errors](https://github.com/openclaw/openclaw/pull/36794)

4693. [Media: resolve relative MEDIA paths against allowed roots](https://github.com/openclaw/openclaw/pull/37126)

4694. [fix\(agents\): skip compaction API call when session has no real messages](https://github.com/openclaw/openclaw/pull/36451)

4695. [Fix/UI stale private gateway url](https://github.com/openclaw/openclaw/pull/34067)

4696. [Feature: Separate context visibility from response triggering in group chats \(allowFrom drops pending history\)](https://github.com/openclaw/openclaw/issues/37172)

4697. [WhatsApp outbound replies lost when gateway restarts during in-flight agent run](https://github.com/openclaw/openclaw/issues/5758)

4698. [Setup silently syncs OAuth credentials from other CLI tools without user consent](https://github.com/openclaw/openclaw/issues/5130)

4699. [Web UI remains 'disconnected' \(Code 1008\) despite correct CLAWDBOT GATEWAY TOKEN environment variable and URL paramet...](https://github.com/openclaw/openclaw/issues/6085)

4700. [Security Audit: 29 Critical/High Vulnerabilities Identified](https://github.com/openclaw/openclaw/issues/8394)

4701. [Telegram inbound messages not reaching agent despite successful polling setup](https://github.com/openclaw/openclaw/issues/8652)

4702. [Voice messages \(OGG\) misidentified as UTF-16 text, injecting ~600KB garbage into session context](https://github.com/openclaw/openclaw/issues/5330)

4703. [Wire up unused systemPrompt field in before agent start plugin hook](https://github.com/openclaw/openclaw/issues/8804)

4704. [\[Bug\] Discord images incorrectly passed to model behind Clash TUN \(fake-ip SSRF block + stale image after fix\)](https://github.com/openclaw/openclaw/issues/27534)

4705. [\[Bug\]: Unbounded Rate Limit Map Enables Memory Exhaustion Attack](https://github.com/openclaw/openclaw/issues/6026)

4706. [\[Bug\]: Sandbox Docker containers run as root without USER directive](https://github.com/openclaw/openclaw/issues/7004)

4707. [Gateway spurious restarts on meta.lastTouchedAt changes](https://github.com/openclaw/openclaw/issues/8442)

4708. [\[Bug\]: Ollama provider models not loaded into model catalog - subagent model override fails](https://github.com/openclaw/openclaw/issues/8819)

4709. [\[Bug\]: Gateway Authentication Has No Rate Limiting](https://github.com/openclaw/openclaw/issues/6998)

4710. [\[Feature\]: Slack plugin should support multiple image attachments per message](https://github.com/openclaw/openclaw/issues/8449)

4711. [\[Bug\]: WhatsApp group messages silently dropped in multi-account setups — resolveGroupPolicyFor missing accountId](https://github.com/openclaw/openclaw/issues/27656)

4712. [Claude/fix heartbeat alignment 0f452](https://github.com/openclaw/openclaw/pull/37147)

4713. [cron.add: jobs created without explicit enabled field are never executed](https://github.com/openclaw/openclaw/issues/8557)

4714. [Feature: Hot-reload bindings without gateway restart \(SIGUSR2 / config.reload-bindings\)](https://github.com/openclaw/openclaw/issues/27706)

4715. [gateway authentication interruption](https://github.com/openclaw/openclaw/issues/4652)

4716. [status: non-core memory plugins reported as 'unavailable'](https://github.com/openclaw/openclaw/issues/8921)

4717. [security: extensions/matrix pulls deprecated request package \(CVE-2023-28155\)](https://github.com/openclaw/openclaw/issues/8497)

4718. [\[Bug\]: screen record fails with "node disconnected" error despite node being connected](https://github.com/openclaw/openclaw/issues/8466)

4719. [\[Feature\]: Native OIDC Authentication for Gateway](https://github.com/openclaw/openclaw/issues/4642)

4720. [Telegram unable to receive cron message](https://github.com/openclaw/openclaw/issues/5339)

4721. [\[Bug\] internal cron scheduler silently discards original message when agent output is empty](https://github.com/openclaw/openclaw/issues/6341)

4722. [feat\(diagnostics-otel\): add security span enrichment with 4 detection…](https://github.com/openclaw/openclaw/pull/27743)

4723. [Isolated session ignores 'to' parameter in agentTurn payload - messages sent to wrong recipient](https://github.com/openclaw/openclaw/issues/7495)

4724. [Cron scheduler skips slots after gateway restart](https://github.com/openclaw/openclaw/issues/9022)

4725. [Cron job nextRunAtMs incorrectly recalculated after gateway restart](https://github.com/openclaw/openclaw/issues/6924)

4726. [feat\(gateway\): add dangerouslyAllowPlaintextInternal config option](https://github.com/openclaw/openclaw/pull/27803)

4727. [Feature Request: Integrate external-content.ts detection with chat.send handler](https://github.com/openclaw/openclaw/issues/8587)

4728. [\[Bug\]: Node ignores exec-approvals.json settings](https://github.com/openclaw/openclaw/issues/8585)

4729. [Security Vulnerability: High Severity Vulnerabilities in 'tar' Dependency](https://github.com/openclaw/openclaw/issues/8518)

4730. [config.patch breaks authentication when adding multi-agent + Discord + local model](https://github.com/openclaw/openclaw/issues/9304)

4731. [sessions.patch model override is racy — subagent starts on default model before patch lands](https://github.com/openclaw/openclaw/issues/27858)

4732. [\[Bug\] heartbeat.model config ignored - isHeartbeat flag not passed through call chain](https://github.com/openclaw/openclaw/issues/9621)

4733. [bug: consecutive assistant messages cause tool use/tool result mismatch for Anthropic API](https://github.com/openclaw/openclaw/issues/27889)

4734. [fix\(chat\): preserve newlines in user messages across page refresh](https://github.com/openclaw/openclaw/pull/27914)

4735. [fix\(agents\): atomic subagent model override to fix spawn race \( 27858\)](https://github.com/openclaw/openclaw/pull/27955)

4736. [\[Bug\]: Slack: /new and /reset commands broken when sent with mention \(fix provided in bug report\)](https://github.com/openclaw/openclaw/issues/9937)

4737. [\[Bug\]: Gateway canvas host bypasses auth and serves files unauthenticated](https://github.com/openclaw/openclaw/issues/9517)

4738. [\[Bug\]: Gateway authentication token exposed in URL query parameters](https://github.com/openclaw/openclaw/issues/9435)

4739. [Add Claude Opus 4.6 \(claude-opus-4-6\) model support](https://github.com/openclaw/openclaw/issues/10124)

4740. [Feature: Outbound allowlist for messaging channels \(allowTo\)](https://github.com/openclaw/openclaw/issues/6324)

4741. [Feature: configurable ssrfPolicy for Mattermost extension \(private network media fetch\)](https://github.com/openclaw/openclaw/issues/27986)

4742. [Cron scheduler: nextRunAtMs not recomputed after editing cron expr/timezone](https://github.com/openclaw/openclaw/issues/27996)

4743. [Cron scheduler stops firing jobs after config.patch restart](https://github.com/openclaw/openclaw/issues/10353)

4744. [Cron scheduler skips jobs after mid-day gateway restart](https://github.com/openclaw/openclaw/issues/10021)

4745. [\[Bug\] Cron jobs skip scheduled runs after gateway restart \(no catch-up\)](https://github.com/openclaw/openclaw/issues/10389)

4746. [Feature: Live progress narration on messaging channels with configurable verbosity](https://github.com/openclaw/openclaw/issues/9773)

4747. [\[Bug\] Cron scheduler miscalculates nextWakeAtMs after gateway restart, skipping scheduled jobs](https://github.com/openclaw/openclaw/issues/10045)

4748. [cron: onTimer forceReload can defer due jobs indefinitely](https://github.com/openclaw/openclaw/issues/10269)

4749. [config.patch: does not deep-create intermediate keys \(returns 'invalid config' for valid schema paths\)](https://github.com/openclaw/openclaw/issues/28125)

4750. [feat\(cron\): support multiple delivery recipients in cron jobs](https://github.com/openclaw/openclaw/issues/28135)

4751. [\[Bug\]: Cron scheduler starts but timer never fires — jobs never execute](https://github.com/openclaw/openclaw/issues/10251)

4752. [Feature Request: Discord System Access Control \(Owner/Admin Gate\)](https://github.com/openclaw/openclaw/issues/28137)

4753. [Cron jobs can silently skip scheduled runs after rapid gateway restarts](https://github.com/openclaw/openclaw/issues/10472)

4754. [\[Bug\]: Periodic cron jobs do not run](https://github.com/openclaw/openclaw/issues/10401)

4755. [\[Feature\]: Auto-inject shared context files into sub-agent sessions](https://github.com/openclaw/openclaw/issues/10832)

4756. [\[Critical Safety\] Global Killswitch - Central authority to disable ALL OpenClaw instances](https://github.com/openclaw/openclaw/issues/5585)

4757. [Cron scheduler skips next occurrence after service restart](https://github.com/openclaw/openclaw/issues/10789)

4758. [\[Bug\]: Agent-to-Agent Conversation Not Working Despite Configuration](https://github.com/openclaw/openclaw/issues/10667)

4759. [\[Bug\]: Gateway service install failed: schtasks create failed: ERROR: The stub received bad](https://github.com/openclaw/openclaw/issues/5026)

4760. [\[Bug\]: BlueBubbles attachment filename allows multipart header injection](https://github.com/openclaw/openclaw/issues/10333)

4761. [\[Bug\]: Webhook Body Read Without Timeout Enables Slow-Loris DoS](https://github.com/openclaw/openclaw/issues/6023)

4762. [\[Bug\]: Multiple in-memory caches grow unbounded, risking memory exhaustion](https://github.com/openclaw/openclaw/issues/4948)

4763. [\[Feature\]: Security Hardening: Sandbox Isolation, Path Sanitization, and Browser Auth](https://github.com/openclaw/openclaw/issues/4166)

4764. [\[Bug\]: Cron Store Silently Returns Empty Jobs on Any Read Error](https://github.com/openclaw/openclaw/issues/10208)

4765. [BlueBubbles: Always use private-api method to prevent AppleScript hangs](https://github.com/openclaw/openclaw/issues/1911)

4766. [Docs: cron.update uses 'id' but schema requires 'jobId'](https://github.com/openclaw/openclaw/issues/11365)

4767. [Plugin lifecycle hooks: onInstall/onUpdate for setup scripts](https://github.com/openclaw/openclaw/issues/28259)

4768. [\[Bug\]: Canvas/A2UI authorization can be bypassed by IP co-tenancy](https://github.com/openclaw/openclaw/issues/11733)

4769. [feat\(ui\): support drag-and-drop image upload in chat input \(fix: 28226\)](https://github.com/openclaw/openclaw/pull/28356)

4770. [\[Feature\]: Exec approval messages: render command in monospace](https://github.com/openclaw/openclaw/issues/11917)

4771. [\[Bug\]: Errror on running "npm i -g openclaw"](https://github.com/openclaw/openclaw/issues/11932)

4772. [Cron job state persists stale nextRunAtMs after gateway crash/restart](https://github.com/openclaw/openclaw/issues/11835)

4773. [fix\(telegram\): increase autoSelectFamilyAttemptTimeout to 5000ms](https://github.com/openclaw/openclaw/pull/28541)

4774. [Compaction safeguard silently loses messages when summarization fails](https://github.com/openclaw/openclaw/issues/10100)

4775. [Add Kumiho Cognitive Memory to community plugins](https://github.com/openclaw/openclaw/pull/28668)

4776. [QMD memory search silently returns empty in Discord guild channels \(default scope denies chatType 'channel'\)](https://github.com/openclaw/openclaw/issues/10191)

4777. [feat\(ui\): add drag-and-drop support for chat image attachments \( 29054\)](https://github.com/openclaw/openclaw/pull/29059)

4778. [TTS ignores ElevenLabs provider config, possibly falls back to OpenAI](https://github.com/openclaw/openclaw/issues/12383)

4779. [feat\(discord\): Guild-level allowAll to auto-allow all channels in a guild](https://github.com/openclaw/openclaw/issues/12479)

4780. [fix\(cli\): respect OPENCLAW HIDE BANNER in route-first path](https://github.com/openclaw/openclaw/pull/29150)

4781. [\[Bug\]: Unable to use QMD without OpenAI auth being configured](https://github.com/openclaw/openclaw/issues/9143)

4782. [fix\(webchat\): preserve streamed text when final event carries no message](https://github.com/openclaw/openclaw/pull/29232)

4783. [\[Feature\]: Include brew install in Dockerfile](https://github.com/openclaw/openclaw/issues/3987)

4784. [URGENT SECURITY: Please delete PR 12847 containing sensitive data](https://github.com/openclaw/openclaw/issues/12861)

4785. [SECURITY: Please delete PR 12847 — leaked credentials](https://github.com/openclaw/openclaw/issues/12862)

4786. [\[BUG\] exec tool fails with "spawn EBADF" in macOS LaunchAgent context](https://github.com/openclaw/openclaw/issues/10660)

4787. [docs\(plugins\): add VibeClaw to community plugins](https://github.com/openclaw/openclaw/pull/29376)

4788. [Security Enhancements: Bot Lockdown, Model Upgrade, and Tailscale Serve](https://github.com/openclaw/openclaw/issues/12824)

4789. [security: add SKILL.md static analysis to skill scanner](https://github.com/openclaw/openclaw/pull/29426)

4790. [memory: respect explicit provider local when resolved provider is auto \(fixes 29318\)](https://github.com/openclaw/openclaw/pull/29493)

4791. [\[Security\] Tailscale Whois Trusts Loopback-Sourced Proxy Headers](https://github.com/openclaw/openclaw/issues/13153)

4792. [\[Bug\]: Possible security problem with the .svg file](https://github.com/openclaw/openclaw/issues/5170)

4793. [\[Security\] Plugin System: Ajv Permissive Defaults and Temp Directory Cleanup](https://github.com/openclaw/openclaw/issues/13165)

4794. [\[Security\] Telegram Bot Token Exposed in File Download URLs](https://github.com/openclaw/openclaw/issues/13163)

4795. [\[Security\] escapeHtmlAttr Missing Single Quote Escape in Telegram HTML Rendering](https://github.com/openclaw/openclaw/issues/13164)

4796. [\[Security\] Discord Client Initialized with Dummy Crypto Keys](https://github.com/openclaw/openclaw/issues/13162)

4797. [fix bug: exec tool accepts cmd alias and empty args \( 29458\)](https://github.com/openclaw/openclaw/pull/29513)

4798. [\[Security\] Atomic Config Write Race Condition on Windows](https://github.com/openclaw/openclaw/issues/13160)

4799. [\[Security\] Zero Unit Tests for SSRF IP/Hostname Blocking Functions](https://github.com/openclaw/openclaw/issues/13158)

4800. [\[Security\] Slack Empty Allowlist Defaults to Open Access](https://github.com/openclaw/openclaw/issues/13161)

4801. [\[Security\] isPrivateIpv4 Missing Reserved IP Ranges \(240.0.0.0/4, Broadcast, TEST-NET\)](https://github.com/openclaw/openclaw/issues/13157)

4802. [\[Security\] OPENCLAW BUNDLED PLUGINS DIR Environment Variable Hijacking](https://github.com/openclaw/openclaw/issues/13155)

4803. [\[Security\] Dual SSRF Implementation Creates Maintenance Risk](https://github.com/openclaw/openclaw/issues/13156)

4804. [\[Security\] isPrivateIpAddress Does Not Handle Non-Standard IP Encodings](https://github.com/openclaw/openclaw/issues/13154)

4805. [\[Security\] Telegram Webhook Secret Not Enforced at Runtime](https://github.com/openclaw/openclaw/issues/13150)

4806. [\[Security\] No CSRF Protection on Canvas Localhost Bypass](https://github.com/openclaw/openclaw/issues/13151)

4807. [\[Security\] Session Key IDOR via x-openclaw-session-key Header](https://github.com/openclaw/openclaw/issues/13152)

4808. [\[Security\] deepMerge and applyMergePatch Missing proto Key Filtering](https://github.com/openclaw/openclaw/issues/13149)

4809. [\[Security\] Config $include Allows Arbitrary File Reads via Path Traversal](https://github.com/openclaw/openclaw/issues/13148)

4810. [\[Security\] SSRF via Configurable Base URLs \(Firecrawl, Perplexity\) Fed to Bare fetch\(\)](https://github.com/openclaw/openclaw/issues/13146)

4811. [\[Security\] Telegram: Callback Data Injection Bypasses Mention-Gating via forceWasMentioned](https://github.com/openclaw/openclaw/issues/13147)

4812. [\[Security\] Slack Media Fetch: SSRF via Unvalidated Redirect Following](https://github.com/openclaw/openclaw/issues/13145)

4813. [After using it for a period of time, session accumulation issues have arisen.](https://github.com/openclaw/openclaw/issues/12723)

4814. [\[Feature\]: Improve code quality please!!!](https://github.com/openclaw/openclaw/issues/9245)

4815. [BUG gateway.controlUi.allowInsecureAuth does not prevent device signature validation - all dashboard connections fail...](https://github.com/openclaw/openclaw/issues/2248)

4816. [\[Analysis\] Low-Hanging Fruits: 15 Quick Wins from Issue Triage](https://github.com/openclaw/openclaw/issues/9341)

4817. [fixes 21653 Custom API providers defaulted to a 4096-token context …](https://github.com/openclaw/openclaw/pull/29619)

4818. [exec allowlist: heredocs should not be treated as blocked redirections](https://github.com/openclaw/openclaw/issues/13750)

4819. [Grok \(xAI\) web search returns empty — output text is null in Responses API](https://github.com/openclaw/openclaw/issues/13320)

4820. [Media: accept whitespace around MEDIA directive colon](https://github.com/openclaw/openclaw/pull/29647)

4821. [fix\(minimax\): split OAuth into separate Global and CN providers](https://github.com/openclaw/openclaw/pull/29658)

4822. [Fix/prod issues volume exec browser](https://github.com/openclaw/openclaw/pull/29750)

4823. [feat\(heartbeat\): stage runtime safety phase-1 draft](https://github.com/openclaw/openclaw/pull/29816)

4824. [feat\(whatsapp\): add group metadata service for runtime group name resolution](https://github.com/openclaw/openclaw/pull/29824)

4825. [fix\(nodes\): cap screen record duration to prevent long-running tool calls](https://github.com/openclaw/openclaw/pull/29839)

4826. [Zh cn localized links](https://github.com/openclaw/openclaw/pull/36418)

4827. [docs: add openclaw-guardian to community plugins](https://github.com/openclaw/openclaw/pull/29866)

4828. [Agents: force loopback for sessions spawn gateway calls](https://github.com/openclaw/openclaw/pull/29871)

4829. [fix: extend replyToId resolution to all channel types in route-reply](https://github.com/openclaw/openclaw/pull/29897)

4830. [feat\(mattermost\): add queue recovery for scale-to-zero deployments](https://github.com/openclaw/openclaw/pull/29900)

4831. [Add Community plugins - openclaw-dingtalk](https://github.com/openclaw/openclaw/pull/29913)

4832. [Linear plugin: per-agent API key support via keychain](https://github.com/openclaw/openclaw/issues/29061)

4833. [feat\(lifecycle\): inbound turn tracking with orphan recovery and abort coordination](https://github.com/openclaw/openclaw/pull/30011)

4834. [feat\(lifecycle\): persistent inbound dedup across gateway restarts](https://github.com/openclaw/openclaw/pull/30012)

4835. [feat: Dual-LLM content sanitizer \(after external content wrap hook + blockrun-sanitizer plugin\)](https://github.com/openclaw/openclaw/pull/30046)

4836. [\[Bug\]: LINE webhook acknowledges events before processing and drops failures silently](https://github.com/openclaw/openclaw/issues/18775)

4837. [Telegram multi-account: document/guard against missing accounts.default causing default routing surprises](https://github.com/openclaw/openclaw/issues/32137)

4838. [feat\(matrix\): add historyLimit and dmHistoryLimit config support](https://github.com/openclaw/openclaw/pull/30094)

4839. [\[Feature\]: Allow sandboxed sessions to spawn ACP sessions \(via host proxy/bridge\)](https://github.com/openclaw/openclaw/issues/32935)

4840. [Agent cannot distinguish owner vs contact messages in DM history](https://github.com/openclaw/openclaw/issues/32061)

4841. [fix\(agents\): set preserveSignatures to isAnthropic in resolveTranscriptPolicy to prevent thinking block corruption](https://github.com/openclaw/openclaw/issues/32526)

4842. [\[Docs\]: Add Docker DOCKER-USER hardening guidance for UFW users](https://github.com/openclaw/openclaw/issues/27612)

4843. [security: drop WhatsApp fromMe messages \(parity with iMessage\)](https://github.com/openclaw/openclaw/pull/30160)

4844. [\[Feature\]: channels.discord.token should support SecretRef \(env source\)](https://github.com/openclaw/openclaw/issues/32445)

4845. [Secrets: expand SecretRef scope to channel credentials \(botToken, webhookSecret\)](https://github.com/openclaw/openclaw/issues/28306)

4846. [\[Bug\]: \[Security\]: Session status message leaks partial API token to end users](https://github.com/openclaw/openclaw/issues/32970)

4847. [fix\(control-ui\): prevent infinite render loop in cron form name field](https://github.com/openclaw/openclaw/pull/30271)

4848. [Agents: improve z.ai GLM-5 integration and failover](https://github.com/openclaw/openclaw/pull/19326)

4849. [test: stabilize memory/media/respawn tests under guarded network](https://github.com/openclaw/openclaw/pull/37089)

4850. [follow head](https://github.com/openclaw/openclaw/pull/37107)

4851. [fix\(agents\): avoid stall when embedded run state lags behind terminal lifecycle outcome](https://github.com/openclaw/openclaw/pull/36205)

4852. [Fix: nested run completion routing for run-mode subagents](https://github.com/openclaw/openclaw/pull/36125)

4853. [fix: Bug: Orphaned parent session when subagent session is cleaned up before runTimeout fires \( 35791\)](https://github.com/openclaw/openclaw/pull/35797)

4854. [fix\(browser\): accept openclaw driver in Zod schema](https://github.com/openclaw/openclaw/pull/35627)

4855. [docs: add PR description checklist to CONTRIBUTING](https://github.com/openclaw/openclaw/pull/35611)

4856. [fix\(config\): add domain field to discovery.wideArea schema](https://github.com/openclaw/openclaw/pull/35631)

4857. [fix\(gateway\): add --allow-unconfigured flag and improve control UI or…](https://github.com/openclaw/openclaw/pull/37055)

4858. [fix\(daemon\): patch OPENCLAW SERVICE VERSION in gateway.cmd on Windows restart](https://github.com/openclaw/openclaw/pull/36315)

4859. [fix\(slack\): auto-thread message tool replies in DM sessions](https://github.com/openclaw/openclaw/pull/34483)

4860. [fix\(cli\): prevent Infinity% cached in status output when totalTokens is 0](https://github.com/openclaw/openclaw/pull/37059)

4861. [Feat/sandbox docker volumes strategies](https://github.com/openclaw/openclaw/pull/27349)

4862. [fix\(sandbox\): add fallback for container path resolution in fs-path r…](https://github.com/openclaw/openclaw/pull/27237)

4863. [Fix model-usage skill install on Intel: restrict CodexBar to ARM64](https://github.com/openclaw/openclaw/pull/25849)

4864. [feat\(agents\): flush reply pipeline before compaction wait](https://github.com/openclaw/openclaw/pull/35489)

4865. [feat\(telegram/acp\): Topic Binding, Pin Binding Message, Fix Spawn Param Parsing](https://github.com/openclaw/openclaw/pull/36683)

4866. [fix\(telegram\): add HTML parse fallback for media captions](https://github.com/openclaw/openclaw/pull/37050)

4867. [fix\(whatsapp\): reject empty/non-numeric input in toWhatsappJid](https://github.com/openclaw/openclaw/pull/37045)

4868. [fix: remove double Markdown-to-mrkdwn conversion in Slack native streaming](https://github.com/openclaw/openclaw/pull/34682)

4869. [Fix: avoid double converting markdown for Slack native streaming](https://github.com/openclaw/openclaw/pull/34716)

4870. [fix\(synology-chat\): propagate delivery failure from dispatch callback](https://github.com/openclaw/openclaw/pull/36467)

4871. [Fix/feishu allowlist markdown envelope security](https://github.com/openclaw/openclaw/pull/36967)

4872. [docs: Add guide for external secret managers \(Doppler, 1Password, Vault\)](https://github.com/openclaw/openclaw/pull/33795)

4873. [Memory: handle SecretRef keys in doctor embeddings](https://github.com/openclaw/openclaw/pull/36835)

4874. [fix\(config\): support bracket notation in paths for keys with periods](https://github.com/openclaw/openclaw/pull/36867)

4875. [Companion re-pair after macOS point update should auto-approve when isRepair true and deviceId+publicKey match](https://github.com/openclaw/openclaw/issues/36973)

4876. [fix\(doctor,memory\): guard apiKey.trim\(\) against non-string SecretRef values](https://github.com/openclaw/openclaw/pull/35665)

4877. [fix\(docs\): remove broken anchor link in FAQ Xfinity/SSL section](https://github.com/openclaw/openclaw/pull/36999)

4878. [feat: Add sessions repair command to recover orphaned transcripts](https://github.com/openclaw/openclaw/pull/36806)

4879. [fix\(gateway\): auto-approve companion re-pair when isRepair and device…](https://github.com/openclaw/openclaw/pull/36997)

4880. [\[Security\] Clawguard: OpenClaw skills/plugins scanner & guard \(open-source\)](https://github.com/openclaw/openclaw/issues/36990)

4881. [Security Roadmap: Protecting API Keys from Agent Access](https://github.com/openclaw/openclaw/issues/11829)

4882. [fix\(agents\): recognize model context window exceeded as context overflow error](https://github.com/openclaw/openclaw/pull/35940)

4883. [Fix: Feishu channel parity for allowlist, markdown, envelope, and security fix](https://github.com/openclaw/openclaw/pull/34583)

4884. [feat: add before skills load hook](https://github.com/openclaw/openclaw/pull/36168)

4885. [Diffs: restore system prompt guidance](https://github.com/openclaw/openclaw/pull/36904)

4886. [Fix\(security\): add input validation to prevent unsafe code execution in evaluateViaPlaywright](https://github.com/openclaw/openclaw/pull/34313)

4887. [Feat\(logs-ui\): Add select/deselect all buttons](https://github.com/openclaw/openclaw/pull/24965)

4888. [feat\(uninstall\): add --zap mode for complete CLI cleanup](https://github.com/openclaw/openclaw/pull/28256)

4889. [fix: resolve test and build failures from upstream merge](https://github.com/openclaw/openclaw/pull/36903)

4890. [feat\(scripts\): add AGENTS.md / CLAUDE.md quality linter](https://github.com/openclaw/openclaw/pull/29495)

4891. [feat\(security\): add markdown-based skill safety scanner for SKILL.md files](https://github.com/openclaw/openclaw/pull/29494)

4892. [feat\(nostr\): Update Nostr Channel to Support Rendering, Thinking, Tools Calls, etc. \[NIP-63\]](https://github.com/openclaw/openclaw/pull/19282)

4893. [fix\(config\): hash merged schema cache key inputs](https://github.com/openclaw/openclaw/pull/36661)

4894. [fix\(config\): prevent bindings loss on runtime snapshot write](https://github.com/openclaw/openclaw/pull/34996)

4895. [Support Anthropic 1M context window for Amazon Bedrock provider](https://github.com/openclaw/openclaw/issues/31257)

4896. [fix: abort streaming runs after 90s of inactivity](https://github.com/openclaw/openclaw/pull/21555)

4897. [Fix: resolve 34833 fix\(slack\): app mention events silently dropped b…](https://github.com/openclaw/openclaw/pull/34850)

4898. [fix: fix\(slack\): app mention events silently dropped by dedup cache when message event arrives first \( 34833\)](https://github.com/openclaw/openclaw/pull/34878)

4899. [fix\(slack\): pass mediaLocalRoots to loadWebMedia for agent workspace paths](https://github.com/openclaw/openclaw/pull/30888)

4900. [fix\(auth\): grant senderIsOwner for internal channels with operator.admin scope](https://github.com/openclaw/openclaw/pull/35704)

4901. [hooks: support { skip: true } in before agent start to prevent agent run](https://github.com/openclaw/openclaw/pull/32802)

4902. [fix: no prompt cache hits on non-openrouter-anthropic providers needing cache control markers](https://github.com/openclaw/openclaw/pull/25706)

4903. [fix\(config\): hash schema cache key to prevent RangeError with many plugins](https://github.com/openclaw/openclaw/pull/36546)

4904. [\[Issue 36671\] \[Feature\]: Hooks extensions for security plugins \(and more\)](https://github.com/openclaw/openclaw/pull/36718)

4905. [Fix: TUI cron/connector permission \(operator.admin scope\)](https://github.com/openclaw/openclaw/pull/35673)

4906. [fix: \[Bug\]: Version 2026.3.2 TUI does not have cron / connector permission \( 35658\)](https://github.com/openclaw/openclaw/pull/35666)

4907. [fix\(ui\): catch marked.js parse errors to prevent Control UI crash](https://github.com/openclaw/openclaw/pull/36445)

4908. [fix: Anthropic insufficient quota HTTP 400 does not trigger failover \( 23440\)](https://github.com/openclaw/openclaw/pull/23502)

4909. [Mission Control: show Artifacts/Deliverables badge in Sessions \(backend-supported\)](https://github.com/openclaw/openclaw/issues/36803)

4910. [gateway status probe ignores gateway.tls.enabled — always uses ws:// and rejects self-signed certs](https://github.com/openclaw/openclaw/issues/22678)

4911. [Feature: pre-exec hook for shell command interception \(dcg integration\)](https://github.com/openclaw/openclaw/issues/36796)

4912. [fix\(ui\): hoist lifecycle connect test mocks](https://github.com/openclaw/openclaw/pull/36788)

4913. [fix\(ui\): bump dompurify to 3.3.2](https://github.com/openclaw/openclaw/pull/36781)

4914. [Compaction/Safeguard: add summary quality audit retries](https://github.com/openclaw/openclaw/pull/25556)

4915. [\[Bug\]: Gateway crashes with dual-account Telegram config under systemd](https://github.com/openclaw/openclaw/issues/36742)

4916. [fix\(nodes\): fallback when system.run.prepare is unavailable](https://github.com/openclaw/openclaw/pull/36504)

4917. [Discord channel-edit does not pass appliedTags to API \(forum post tags\)](https://github.com/openclaw/openclaw/issues/36736)

4918. [fix: require tool use when a run explicitly depends on tools](https://github.com/openclaw/openclaw/pull/36696)

4919. [fix: log warning when exec-approvals policy is clamped by config defaults](https://github.com/openclaw/openclaw/pull/26979)

4920. [fix: drop redacted thinking blocks in dropThinkingBlocks](https://github.com/openclaw/openclaw/pull/35121)

4921. [feat: restore extension modes and indexed snapshot tooling](https://github.com/openclaw/openclaw/pull/36693)

4922. [fix\(cron\): coerce string-typed everyMs/anchorMs in legacy stored data](https://github.com/openclaw/openclaw/pull/35096)

4923. [refactor\(agents\): share failover HTTP status classification](https://github.com/openclaw/openclaw/pull/36615)

4924. [Add gateway resilience modules \(T-IMPACT-002\)](https://github.com/openclaw/openclaw/pull/33297)

4925. [fix\(agents\): set preserveSignatures to isAnthropic in resolveTranscriptPolicy](https://github.com/openclaw/openclaw/pull/32813)

4926. [fix\(gateway\): disable block streaming for webchat sessions](https://github.com/openclaw/openclaw/pull/33706)

4927. [fix\(gateway\): resolve authToken before env-var fallbacks](https://github.com/openclaw/openclaw/pull/17568)

4928. [fix\(discord\): pass resolved cfg to send functions for SecretRef support](https://github.com/openclaw/openclaw/pull/33574)

4929. [fix\(agents\): preserve thinking block signatures for Anthropic providers](https://github.com/openclaw/openclaw/pull/36234)

4930. [security: harden media server response headers](https://github.com/openclaw/openclaw/pull/33669)

4931. [docs: fix trailing slash in formal-verification link](https://github.com/openclaw/openclaw/pull/33675)

4932. [security: disable X-Powered-By in browser control servers](https://github.com/openclaw/openclaw/pull/33676)

4933. [security: add Permissions-Policy header to Control UI responses](https://github.com/openclaw/openclaw/pull/33686)

4934. [docs: replace em-dashes with hyphens in headings](https://github.com/openclaw/openclaw/pull/33729)

4935. [security: add Permissions-Policy to diffs viewer responses](https://github.com/openclaw/openclaw/pull/33731)

4936. [security: apply default security headers to canvas host server](https://github.com/openclaw/openclaw/pull/33753)

4937. [security: apply default security headers to extension relay server](https://github.com/openclaw/openclaw/pull/33793)

4938. [feat\(tui\): inline image rendering via MEDIA: protocol and pi-tui](https://github.com/openclaw/openclaw/pull/23764)

4939. [fix\(webchat\): persist chat attachments after guards and expose media paths](https://github.com/openclaw/openclaw/pull/22781)

4940. [Add token hardening modules for gateway \(T-ACCESS-003\)](https://github.com/openclaw/openclaw/pull/32373)

4941. [\[Bug\]: Issue Title: agents list tool only returns "main" despite multiple agents configured in CLI](https://github.com/openclaw/openclaw/issues/36634)

4942. [feat\(extensions\): add VibeClaw — skill discovery via Vibe Index](https://github.com/openclaw/openclaw/pull/28487)

4943. [Windows companion \(node\) app](https://github.com/openclaw/openclaw/pull/24861)

4944. [fix\(models\): default OpenAI Codex to gpt-5.4](https://github.com/openclaw/openclaw/pull/36613)

4945. [\[Issue 36551\] Security: make cron webhook destination rejection explicit \(no silent disable\)](https://github.com/openclaw/openclaw/pull/36596)

4946. [\[Issue 36552\] Security: harden pairing-store path normalization against traversal](https://github.com/openclaw/openclaw/pull/36597)

4947. [\[Issue 36549\] Security: enforce ID-only System Owner authorization paths in Discord](https://github.com/openclaw/openclaw/pull/36594)

4948. [\[Issue 36550\] Security: align doctor-system-owner Discord token detection with runtime security checks](https://github.com/openclaw/openclaw/pull/36595)

4949. [feat\(adapters\): add sendPayload to batch-a \(BlueBubbles, iMessage, Signal, Telegram, WhatsApp\)](https://github.com/openclaw/openclaw/pull/30141)

4950. [compose: remove gateway token env injection](https://github.com/openclaw/openclaw/pull/36582)

4951. [feat\(plugins\): add appendSystemPrompt to hook results](https://github.com/openclaw/openclaw/pull/35151)

4952. [fix\(cron\): enable delivery context for systemEvent jobs with --wake now](https://github.com/openclaw/openclaw/pull/34715)

4953. [docs\(zh-CN\): add Diffs tool page with correct internal links](https://github.com/openclaw/openclaw/pull/36570)

4954. [audit\(security\): add 5 missing threat-model audit checks](https://github.com/openclaw/openclaw/pull/36307)

4955. [test\(config\): add unit tests for port-defaults module](https://github.com/openclaw/openclaw/pull/36572)

4956. [test\(config\): add unit tests for backup-rotation module](https://github.com/openclaw/openclaw/pull/36561)

4957. [fix\(memory\): use WAL journal mode for SQLite memory index](https://github.com/openclaw/openclaw/pull/36535)

4958. [feishu: detect mention-prefixed group slash commands](https://github.com/openclaw/openclaw/pull/36011)

4959. [fix\(gateway\): refresh stale OPENCLAW SERVICE VERSION at startup](https://github.com/openclaw/openclaw/pull/36509)

4960. [fix\(feishu\): accept groupPolicy "allowall" as alias for "open"](https://github.com/openclaw/openclaw/pull/36358)

4961. [fix\(cron\): return error when payload model override is disallowed](https://github.com/openclaw/openclaw/pull/36503)

4962. [Mattermost: switch plugin-sdk imports to scoped subpaths](https://github.com/openclaw/openclaw/pull/36480)

4963. [docs: translate node.md to Chinese\(zh-CN\)](https://github.com/openclaw/openclaw/pull/36113)

4964. [fix\(gateway\): include pairing requestId in close reason and recovery hints](https://github.com/openclaw/openclaw/pull/24763)

4965. [fix\(tools\): enforce global inline-secret blocking for tool inputs](https://github.com/openclaw/openclaw/pull/22873)

4966. [fix\(security\): add brute-force protection to pairing code validation](https://github.com/openclaw/openclaw/pull/32956)

4967. [fix\(security\): fail-closed local attachment path validation](https://github.com/openclaw/openclaw/pull/26556)

4968. [fix\(security\): ignore Discord embed preview text in agent input](https://github.com/openclaw/openclaw/pull/26555)

4969. [fix\(security\): enforce group chat agent allowlist in routing](https://github.com/openclaw/openclaw/pull/26544)

4970. [fix\(feishu\): normalize legacy groupPolicy allowall to open](https://github.com/openclaw/openclaw/pull/36355)

4971. [fix\(feishu\): strip bot mention in group context so slash commands are recognized](https://github.com/openclaw/openclaw/pull/36016)

4972. [\[Feature\]: Add ssrfPolicy config support for web fetch tool \(parity with browser\)](https://github.com/openclaw/openclaw/issues/25322)

4973. [fix\(feishu\): use probed botName for group mention checks](https://github.com/openclaw/openclaw/pull/36391)

4974. [feat\(adapters\): add sendPayload to batch-c \(Feishu, IRC, Matrix, Nextcloud-Talk, Nostr, Tlon, Twitch\)](https://github.com/openclaw/openclaw/pull/30143)

4975. [feat\(outbox\): write-ahead outbox with recovery worker and delivery tracking](https://github.com/openclaw/openclaw/pull/30009)

4976. [fix\(feishu\): add HTTP timeout to prevent per-chat queue deadlocks](https://github.com/openclaw/openclaw/pull/36430)

4977. [\[Feature\]: Self-healing gateway skill \(openclaw-doctor\) — autonomous diagnostics & auto-fix](https://github.com/openclaw/openclaw/issues/36455)

4978. [feat\(skills\): add self-improvement skill for continuous learning](https://github.com/openclaw/openclaw/pull/33754)

4979. [feat\(skills\): add media-collector for automated content aggregation](https://github.com/openclaw/openclaw/pull/33755)

4980. [feat\(outbound\): prefer sendPayload for all payloads when adapter supports it](https://github.com/openclaw/openclaw/pull/29997)

4981. [feat\(outbox\): migrate delivery queue from file-based to SQLite outbox](https://github.com/openclaw/openclaw/pull/29998)

4982. [feat\(skills\): add OpenDiscuz skill — social platform CLI integration](https://github.com/openclaw/openclaw/pull/36400)

4983. [fix: normalizeToolParams file path alias skipped when path is empty string \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/36420)

4984. [Add live tool streaming to Control UI; restore per-run recipient scoping](https://github.com/openclaw/openclaw/pull/36240)

4985. [\[Bug\]: run error: HTTP 401: Invalid Authentication](https://github.com/openclaw/openclaw/issues/36270)

4986. [fix\(agents\): clear active run state immediately on embedded timeout](https://github.com/openclaw/openclaw/pull/18432)

4987. [fix\(agents\): suppress exec tool output from channel delivery](https://github.com/openclaw/openclaw/pull/18934)

4988. [fix: normalizeToolParams treats empty string aliases as absent \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/36072)

4989. [fix\(hooks\): plugins can write system prompt but not read it — add read access](https://github.com/openclaw/openclaw/pull/25888)

4990. [fix: drop stale announce-queue items after 5-minute TTL](https://github.com/openclaw/openclaw/pull/21887)

4991. [fix\(net\): respect HTTP proxy env vars in web fetch SSRF dispatcher](https://github.com/openclaw/openclaw/pull/25573)

4992. [docs+adapter: scoped OpenMork integration path \(opt-in, no behavior changes\) \( 32248\)](https://github.com/openclaw/openclaw/pull/36354)

4993. [feat\(HarmonyOS App\): \[AI-assisted\]support openclaw app on HarmonyOS platform](https://github.com/openclaw/openclaw/pull/31174)

4994. [fix: \[Bug\]: Browser warning: unsupported command line switch --disable-blink-features AutomationControlled \( 35721\)](https://github.com/openclaw/openclaw/pull/35727)

4995. [fix\(browser\): remove deprecated --disable-blink-features AutomationControlled flag](https://github.com/openclaw/openclaw/pull/35734)

4996. [fix\(memory\): use WAL journal mode for index database](https://github.com/openclaw/openclaw/pull/36043)

4997. [apps/windows Add Windows desktop app \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30408)

4998. [Test](https://github.com/openclaw/openclaw/pull/35559)

4999. [feat\(teams\): add multi-agent teams implementation](https://github.com/openclaw/openclaw/pull/27382)

5000. [\[Bug\]: Control UI - Core Files refresh never shows external edits](https://github.com/openclaw/openclaw/issues/35428)

去重说明：本页按「标题 + URL」去重后展示。
