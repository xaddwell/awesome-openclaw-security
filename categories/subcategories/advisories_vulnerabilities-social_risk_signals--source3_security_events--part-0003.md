# GitHub Security Event Records（GitHub 安全事件记录）

2001. [fix\(gateway\): bump skills snapshot version on startup so sessions re-snapshot after restart \( 22517\)](https://github.com/openclaw/openclaw/pull/22568)

2002. [Browser: extend control request timeout to 45s \( 28573\)](https://github.com/openclaw/openclaw/pull/28600)

2003. [fix\(plugins\): preserve modular config includes on cli writes](https://github.com/openclaw/openclaw/pull/41096)

2004. [fix\(gateway\): restart on provider transport reload changes](https://github.com/openclaw/openclaw/pull/38358)

2005. [fix\(auth\): mirror onboarding credential writes to provisioned store](https://github.com/openclaw/openclaw/pull/38359)

2006. [fix\(release-check\): validate packaged control UI locale chunks](https://github.com/openclaw/openclaw/pull/39162)

2007. [fix\(telegram\): send fallback when model produces empty output without error](https://github.com/openclaw/openclaw/pull/40769)

2008. [fix\(mcp\): harden MCP loopback server and scope CLI tool access to claude-cli](https://github.com/openclaw/openclaw/pull/35676)

2009. [TUI: session popover preview shows raw security notice wrapper instead of meaningful content](https://github.com/openclaw/openclaw/issues/41522)

2010. [Regression: subagent archiveAfterMinutes \(default 60m\) silently deletes session transcripts with no migration or chan...](https://github.com/openclaw/openclaw/issues/41530)

2011. [Fix/proxy-ip-allow-list](https://github.com/openclaw/openclaw/pull/21305)

2012. [FEAT: EasyRunner hosting support](https://github.com/openclaw/openclaw/pull/40375)

2013. [feat\(exec\): add bubblewrap namespace sandbox for safeBins commands](https://github.com/openclaw/openclaw/pull/39244)

2014. [TTS: implement forward command for post-generation audio delivery](https://github.com/openclaw/openclaw/pull/30114)

2015. [Bug: dangerouslyDisableDeviceAuth not applied in WebSocket validation \(Control UI\)](https://github.com/openclaw/openclaw/issues/41539)

2016. [fix\(config\): exempt talk.apiKey from config redaction for iOS/macOS clients](https://github.com/openclaw/openclaw/pull/14975)

2017. [ui: refactor dashboard-v2 structure and behavior](https://github.com/openclaw/openclaw/pull/36853)

2018. [fix\(web\): resolve account-level ackReaction and allowFrom in group gating](https://github.com/openclaw/openclaw/pull/41506)

2019. [openclaw doctor / configure reverts channels.telegram.dmPolicy from allowlist to pairing](https://github.com/openclaw/openclaw/issues/41537)

2020. [fix\(feishu\): preserve docx block tree order](https://github.com/openclaw/openclaw/pull/40524)

2021. [Fix one-shot exit hangs by tearing down cached memory managers](https://github.com/openclaw/openclaw/pull/40389)

2022. [UI: align Control UI device auth token signing](https://github.com/openclaw/openclaw/pull/41511)

2023. [Feat\(android app\) : Add language override for talk mode](https://github.com/openclaw/openclaw/pull/40764)

2024. [feat\(exec\): mark child command env with OPENCLAW CLI](https://github.com/openclaw/openclaw/pull/41411)

2025. [test\(ui\): update dashboard-v2 coverage and expectations](https://github.com/openclaw/openclaw/pull/36857)

2026. [ui: refresh dashboard-v2 theme and visual styles](https://github.com/openclaw/openclaw/pull/36856)

2027. [fix\(context-engine\): share registry Map across bundled chunks via globalThis](https://github.com/openclaw/openclaw/pull/41513)

2028. [UI/UX overhaul, enhanced theming, chat features, and config organization](https://github.com/openclaw/openclaw/pull/25234)

2029. [fix\(discord\): apply effective maxLinesPerMessage in live replies](https://github.com/openclaw/openclaw/pull/40133)

2030. [\[Bug\]: fs-safe: workspaceOnly: false ignored after gateway restart \(agents can't write outside own workspace\)](https://github.com/openclaw/openclaw/issues/40334)

2031. [fix\(media\): add audio/aac MIME mapping for Signal voice note transcription](https://github.com/openclaw/openclaw/pull/40257)

2032. [fix\(agents\): probe single-provider billing cooldowns](https://github.com/openclaw/openclaw/pull/41422)

2033. [Gateway: add pending node work primitives](https://github.com/openclaw/openclaw/pull/41409)

2034. [fix\(voice-call\): add .ngrok-free.dev to ngrok free tier domain check](https://github.com/openclaw/openclaw/pull/19487)

2035. [\[Bug\]: Custom subagent not listed by /agents and rejected by sessions spawn \(allowed: none\) on 2026.3.8 and 2026.2.26](https://github.com/openclaw/openclaw/issues/41463)

2036. [acp: add regression coverage and smoke-test docs](https://github.com/openclaw/openclaw/pull/41456)

2037. [fix: preserve Anthropic OAuth beta headers for model-header context1m](https://github.com/openclaw/openclaw/pull/41454)

2038. [security: add config/ to .gitignore to prevent credential leaks](https://github.com/openclaw/openclaw/pull/41446)

2039. [feat\(ui\): add Turkish control UI locale](https://github.com/openclaw/openclaw/pull/40405)

2040. [Gateway: tighten node pending drain semantics](https://github.com/openclaw/openclaw/pull/41429)

2041. [Sandbox: avoid config barrel mock crashes in constants](https://github.com/openclaw/openclaw/pull/41439)

2042. [Feature Request: Tool execution hook events \(tool:before, tool:after\)](https://github.com/openclaw/openclaw/issues/7597)

2043. [feat\(chat\): load last message when pressing ArrowUp at start of textarea](https://github.com/openclaw/openclaw/pull/30041)

2044. [Update .gitignore](https://github.com/openclaw/openclaw/pull/29792)

2045. [Manual /compact can fail with "no real conversation messages to summarize" when real messages are only in turnPrefixM...](https://github.com/openclaw/openclaw/issues/41432)

2046. [fix\(discord\): Discord WebSocket disconnects every 10-35 minutes conti…](https://github.com/openclaw/openclaw/pull/41420)

2047. [Hostinger gateway 1090 commits behind main - urgent update needed](https://github.com/openclaw/openclaw/issues/41395)

2048. [docs\(logging\): define diagnostics as the telemetry surface](https://github.com/openclaw/openclaw/pull/41415)

2049. [SIGUSR1 restart crashes on Windows: EBADF bad file descriptor](https://github.com/openclaw/openclaw/issues/19819)

2050. [fix\(agents\): bound compaction retry wait and drain embedded runs on restart](https://github.com/openclaw/openclaw/pull/40324)

2051. [iOS: reconnect gateway on foreground return](https://github.com/openclaw/openclaw/pull/41384)

2052. [WhatsApp: Add account/group systemPrompt hierarchy & fix group policy gating](https://github.com/openclaw/openclaw/pull/40250)

2053. [docs: define hook surface ownership and middleware guidance](https://github.com/openclaw/openclaw/pull/41403)

2054. [/model command in TUI silently fails — model does not change despite sessions.patch succeeding](https://github.com/openclaw/openclaw/issues/29572)

2055. [Doctor: respect explicit cron repair mode](https://github.com/openclaw/openclaw/pull/41385)

2056. [fix\(hooks\): deliver internal hook replies on replyable surfaces](https://github.com/openclaw/openclaw/pull/41375)

2057. [\[ClawDock\] Iteration on the first submission; bug fixes, UX improvements, etc](https://github.com/openclaw/openclaw/pull/23912)

2058. [\[Feature\]: add config validation mode \(strict vs tolerant\) for different operations](https://github.com/openclaw/openclaw/issues/41394)

2059. [fix\(cron\): preserve silent NO REPLY completions](https://github.com/openclaw/openclaw/pull/41287)

2060. [Stale session file locks after SIGUSR1 restart cause all-model failures](https://github.com/openclaw/openclaw/issues/16383)

2061. [Doctor: honor repair gating for legacy cron fixes](https://github.com/openclaw/openclaw/pull/41386)

2062. [Update Dockerfile to node 24](https://github.com/openclaw/openclaw/pull/4116)

2063. [Providers Bug Fix/Feature: add Chutes API-key auth and dynamic model discovery](https://github.com/openclaw/openclaw/pull/37822)

2064. [\[Bug\]: Browser extension relay endpoint /extension returns 404 on version 2026.2.15](https://github.com/openclaw/openclaw/issues/22243)

2065. [docs\(plugins\): add Memory-Munch to community plugin list](https://github.com/openclaw/openclaw/pull/41382)

2066. [fix\(discord\): preserve content-type and skip optimization for animated/WebP images](https://github.com/openclaw/openclaw/pull/41265)

2067. [\[Bug\]: Agent tool calls \(exec, cron\) are isolated and don't affect real filesystem](https://github.com/openclaw/openclaw/issues/40806)

2068. [Update Dockerfile](https://github.com/openclaw/openclaw/pull/41302)

2069. [fix\(gateway\): run before reset hooks for sessions.reset](https://github.com/openclaw/openclaw/pull/41277)

2070. [fix\(skill-creator\): broaden description to trigger on edit/refactor tasks](https://github.com/openclaw/openclaw/pull/41373)

2071. [fix\(gateway\): fail probe immediately on non-JSON ws messages](https://github.com/openclaw/openclaw/pull/41241)

2072. [fix\(slack\): harden no-reply fallback delivery](https://github.com/openclaw/openclaw/pull/40366)

2073. [chore\(skills\): include escaped-path details in warning](https://github.com/openclaw/openclaw/pull/41359)

2074. [fix\(agents\): normalize openai-codex base URLs to /backend-api/codex](https://github.com/openclaw/openclaw/pull/41347)

2075. [ACP runs fail with ACP TURN FAILED via OpenClaw, while direct acpx CLI succeeds](https://github.com/openclaw/openclaw/issues/28708)

2076. [fix\(telegram\): bridge direct delivery to internal message:sent hooks](https://github.com/openclaw/openclaw/pull/40185)

2077. [fix\(plugins\): harden global hook runner singleton state](https://github.com/openclaw/openclaw/pull/40184)

2078. [Agents: add structured error observation logs](https://github.com/openclaw/openclaw/pull/41023)

2079. [fix\(telegram\): use DM thread hook session for plugin commands](https://github.com/openclaw/openclaw/pull/41341)

2080. [remove punycode warning](https://github.com/openclaw/openclaw/pull/40607)

2081. [fix\(agents\): show env var hint when provider API key is missing](https://github.com/openclaw/openclaw/pull/40338)

2082. [\[Bug\]: memorySearch.provider "ollama" fails for localhost/private Ollama endpoints](https://github.com/openclaw/openclaw/issues/41305)

2083. [Add 'bitable' property to AgentConfig type](https://github.com/openclaw/openclaw/pull/27704)

2084. [fix: allow spawnedBy/spawnDepth for ACP sessions](https://github.com/openclaw/openclaw/pull/40316)

2085. [fix\(imessage\): stop sending placeholder as visible text](https://github.com/openclaw/openclaw/pull/40341)

2086. [fix\(update\): surface EBUSY recovery hint when gateway locks install dir on Windows](https://github.com/openclaw/openclaw/pull/40724)

2087. [fix\(cli\): warn about agent-level model overrides on config set](https://github.com/openclaw/openclaw/pull/41268)

2088. [fix\(acp\): propagate setSessionMode gateway errors to client](https://github.com/openclaw/openclaw/pull/41185)

2089. [Mac: prevent local fallback writes on gateway business errors](https://github.com/openclaw/openclaw/pull/26316)

2090. [fix\(discord\): graceful fallback when ffprobe is not installed](https://github.com/openclaw/openclaw/pull/40391)

2091. [Claude/openclaw capabilities summary b pv ka](https://github.com/openclaw/openclaw/pull/41220)

2092. [fix\(acp\): map error states to end turn instead of unconditional refusal](https://github.com/openclaw/openclaw/pull/41187)

2093. [fix: strip consecutive assistant error entries to prevent session poi…](https://github.com/openclaw/openclaw/pull/40643)

2094. [fix\(plugins\): clear discovery cache before install validation](https://github.com/openclaw/openclaw/pull/41245)

2095. [fix\(cli\): recover final assistant reply when gateway payloads are empty](https://github.com/openclaw/openclaw/pull/40988)

2096. [\[Bug\]: '--disable-blink-features AutomationControlled' flag causes Browser Control Service Unavailability for Agent W...](https://github.com/openclaw/openclaw/issues/41234)

2097. [feat: add tirith pre-exec command security scanning](https://github.com/openclaw/openclaw/pull/41117)

2098. [Allow ACP sessions.patch lineage fields on ACP session keys](https://github.com/openclaw/openclaw/pull/40995)

2099. [feat\(exec\): add session-based trust windows for exec approvals](https://github.com/openclaw/openclaw/pull/39126)

2100. [Feature Request: Self-Preservation Guardrails for Agents](https://github.com/openclaw/openclaw/issues/23900)

2101. [\[Feature\] Pre-response enforcement hooks \(hard gates\) for mandatory tool-call / policy rules](https://github.com/openclaw/openclaw/issues/13583)

2102. [dangerouslyDisableDeviceAuth not honored + gateway stop leaves zombie process](https://github.com/openclaw/openclaw/issues/41043)

2103. [Config mutation commands have inconsistent restart semantics \(config.set vs config.patch\)](https://github.com/openclaw/openclaw/issues/41270)

2104. [Feature Request: Supervised Agent-to-Agent Collaboration Sessions](https://github.com/openclaw/openclaw/issues/40325)

2105. [feat: Unified Natural Language Expanso Pipeline Builder & Validator](https://github.com/openclaw/openclaw/pull/20592)

2106. [fix\(gateway\): degrade gracefully when Tailscale mode conflicts with bind host](https://github.com/openclaw/openclaw/pull/35105)

2107. [fix: validate tailscale/bind compatibility at config-write time](https://github.com/openclaw/openclaw/pull/35114)

2108. [fix\(workspace-docs\): transaction session API, CLI registration, type fixes](https://github.com/openclaw/openclaw/pull/35433)

2109. [fix: allow spawnedBy/spawnDepth for ACP sessions in sessions.patch \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/41052)

2110. [fix\(gateway\): allow spawnedBy on ACP sessions](https://github.com/openclaw/openclaw/pull/40851)

2111. [fix\(plugins\): expose inbound/outbound message hook metadata](https://github.com/openclaw/openclaw/pull/40007)

2112. [Allow ACP sessions.patch lineage fields on ACP session keys \( 40995\)](https://github.com/openclaw/openclaw/commit/425bd89b48dd4c01966b1633943717b2d9896a7f)

2113. [Gateway: harden node override policy and security audit checks](https://github.com/openclaw/openclaw/pull/29629)

2114. [feat\(ui\): Add raw JSON diff display in config view](https://github.com/openclaw/openclaw/pull/39837)

2115. [security: fix SSRF vulnerability in matrix-bot-sdk](https://github.com/openclaw/openclaw/pull/12387)

2116. [docs: improve .env.example with comprehensive configuration examples](https://github.com/openclaw/openclaw/pull/12388)

2117. [chore\(deps\): update Hono to v4.11.9](https://github.com/openclaw/openclaw/pull/12386)

2118. [Temp merge 2026.3.8](https://github.com/openclaw/openclaw/pull/41143)

2119. [feat: Atomic OpenClaw Configuration Management](https://github.com/openclaw/openclaw/pull/14313)

2120. [feat: adds domain filtering support to brave](https://github.com/openclaw/openclaw/pull/36680)

2121. [fix\(web-search\): restore OpenRouter compatibility for Perplexity](https://github.com/openclaw/openclaw/pull/39937)

2122. [fix\(ui\): add ?selected to locale option so first render matches active locale](https://github.com/openclaw/openclaw/pull/41180)

2123. [\[Bug\] Himalaya Skill returns raw function call/exec commands instead of natural language response](https://github.com/openclaw/openclaw/issues/41181)

2124. [fix\(exec\): preserve multiline async approval output](https://github.com/openclaw/openclaw/pull/41170)

2125. [Add Search Selection to Onboarding + Add Parallel Provider](https://github.com/openclaw/openclaw/pull/33834)

2126. [feat\(web-search\): add Parallel search provider](https://github.com/openclaw/openclaw/pull/17703)

2127. [docs: add Teams academic chat Canvas MVP host-side guide](https://github.com/openclaw/openclaw/pull/34532)

2128. [docs\(plugins\): add Canvas LMS community plugin listing](https://github.com/openclaw/openclaw/pull/30074)

2129. [fix\(outbound\): strip echoed inbound metadata before delivery](https://github.com/openclaw/openclaw/pull/39863)

2130. [fix\(agents\): strip unsupported schema keywords for Volcengine/Kimi models](https://github.com/openclaw/openclaw/pull/38883)

2131. [fix\(memory\): truncate local embedding input to model context size](https://github.com/openclaw/openclaw/pull/39755)

2132. [fix\(ui\): auto-load usage data on tab open](https://github.com/openclaw/openclaw/pull/41087)

2133. [feat: add NanoGPT as API provider with web search support](https://github.com/openclaw/openclaw/pull/41159)

2134. [Feature: default cron delivery channel/target in config](https://github.com/openclaw/openclaw/issues/41164)

2135. [Feature Request: Native Streaming Response Support for webchat Channel \(SSE/WebSocket\)](https://github.com/openclaw/openclaw/issues/41130)

2136. [gateway: allow Control UI origin checks behind quick tunnel proxies](https://github.com/openclaw/openclaw/pull/26791)

2137. [Async exec result delivery truncates output to ~400 chars and strips newlines](https://github.com/openclaw/openclaw/issues/41152)

2138. [fix\(browser\): expose RFC2544 SSRF config](https://github.com/openclaw/openclaw/pull/41134)

2139. [fix\(model-selection\): Enable xhigh for "openai/gpt-5.3-codex" and allow the text to be dynamically updated](https://github.com/openclaw/openclaw/pull/33000)

2140. [fix\(swiftformat\): exclude generated security policy from formatters](https://github.com/openclaw/openclaw/pull/39969)

2141. [Tests: skip ios-team-id on Windows](https://github.com/openclaw/openclaw/pull/32602)

2142. [fix\(edit\): include current file contents on mismatch](https://github.com/openclaw/openclaw/pull/41124)

2143. [Fix/browser singleton lock docker](https://github.com/openclaw/openclaw/pull/39394)

2144. [fix\(config\): preserve $include directives when writing config](https://github.com/openclaw/openclaw/pull/41095)

2145. [Feat/i18n korean locale v2](https://github.com/openclaw/openclaw/pull/40817)

2146. [fix\(reply\): strip leading session recap scaffolding](https://github.com/openclaw/openclaw/pull/41005)

2147. [fix\(audit\): include Gemini/Grok/Kimi in web search key audit](https://github.com/openclaw/openclaw/pull/34560)

2148. [fix: strip mcp prefix in executeToolCalls tool name lookup](https://github.com/openclaw/openclaw/pull/39168)

2149. [Matrix: fix per-agent mentionPatterns and improve gating logs](https://github.com/openclaw/openclaw/pull/32988)

2150. [Support OpenAI TTS instructions parameter \(gpt-4o-mini-tts\)](https://github.com/openclaw/openclaw/issues/41089)

2151. [Disable Chrome OptGuide/WasmTts model downloads in headless/server mode](https://github.com/openclaw/openclaw/issues/41088)

2152. [\[Bug\] openclaw gateway stop/start fails to recover on macOS 26 — service removed but never re-registered](https://github.com/openclaw/openclaw/issues/40550)

2153. [fix\(slack\): process thread broadcast messages instead of dropping them](https://github.com/openclaw/openclaw/pull/41073)

2154. [Recognize Gemini/Grok/Kimi web search keys in security audit](https://github.com/openclaw/openclaw/pull/41076)

2155. [Enforce executable shell scripts in bundled skills](https://github.com/openclaw/openclaw/pull/41077)

2156. [feat\(extensions\): add A2A cross-network agent-to-agent extension](https://github.com/openclaw/openclaw/pull/40963)

2157. [fix\(web-fetch\): expose ssrfPolicy.allowRfc2544BenchmarkRange config option](https://github.com/openclaw/openclaw/pull/25258)

2158. [\[Feature\]: Configurable pairing message text to stop exposing implementation details \(channels. .pairingMessage\)](https://github.com/openclaw/openclaw/issues/41058)

2159. [fix\(control-ui\): force-refresh agent files](https://github.com/openclaw/openclaw/pull/35488)

2160. [feat\(memory\): pluggable system prompt section for memory plugins](https://github.com/openclaw/openclaw/pull/40126)

2161. [Fix/agent session selection UI](https://github.com/openclaw/openclaw/pull/34250)

2162. [feat: increase Brave search MAX SEARCH COUNT to 20 \(AI-assisted\)](https://github.com/openclaw/openclaw/pull/19379)

2163. [WhatsApp: harden inbound commands and add gate](https://github.com/openclaw/openclaw/pull/41059)

2164. [fix\(kimi-coding\): exclude from thinking signature preservation to prevent turn-2 crashes](https://github.com/openclaw/openclaw/pull/41061)

2165. [fix\(browser\): add auto-retry for tab not found in extension relay](https://github.com/openclaw/openclaw/pull/33107)

2166. [Accept web fetch Firecrawl config in the runtime schema](https://github.com/openclaw/openclaw/pull/41055)

2167. [fix\(gateway\): strip inbound metadata from chat history API \(security fix\)](https://github.com/openclaw/openclaw/pull/39713)

2168. [Plugins/dingtalk: add DingTalk channel integration](https://github.com/openclaw/openclaw/pull/35336)

2169. [\[Bug\]: plugins install resolves and flattens $include directives in openclaw.json](https://github.com/openclaw/openclaw/issues/41050)

2170. [Feature Request: TUI Light Theme / Color Customization Support](https://github.com/openclaw/openclaw/issues/8865)

2171. [fix\(ui\): auto-load usage data when navigating to usage tab](https://github.com/openclaw/openclaw/pull/41041)

2172. [fix\(deps\): patch gaxios to use globalThis.fetch on Node.js 18+ \(fixes 32245\)](https://github.com/openclaw/openclaw/pull/33116)

2173. [feat: Native Computer Use UI Integration \(GPT-5.4 Style\)](https://github.com/openclaw/openclaw/issues/41024)

2174. [fix: hotfix batch -- config schema, ACP sessions, duplicate tool IDs, redaction crash, usage streaming](https://github.com/openclaw/openclaw/pull/41012)

2175. [feat\(memory-lancedb\): add cloud storage support to memory-lancedb](https://github.com/openclaw/openclaw/pull/28720)

2176. [feat: Feishu channel - configurable allowed directories for file upload](https://github.com/openclaw/openclaw/issues/41008)

2177. [feat\(secrets\): support SecretRef in sandbox.docker.env](https://github.com/openclaw/openclaw/pull/38310)

2178. [docs: document that heartbeat does not support model fallback](https://github.com/openclaw/openclaw/pull/40875)

2179. [fix\(gateway\): include read/write in CLI default operator scopes](https://github.com/openclaw/openclaw/pull/21622)

2180. [Feature: configPatch in plugin manifest — automatic config setup on install](https://github.com/openclaw/openclaw/issues/6792)

2181. [fix\(cli\): fix memory search hang — close undici pool + destroy QMD stdio on timeout](https://github.com/openclaw/openclaw/pull/21054)

2182. [fix\(telegram\): defer media group offset completion](https://github.com/openclaw/openclaw/pull/40903)

2183. [fix\(daemon\): extract schtasks result code across Windows versions and locales](https://github.com/openclaw/openclaw/pull/39312)

2184. [\[Feature\]: Unable to reproduce the OpenClaw vulnerability](https://github.com/openclaw/openclaw/issues/40955)

2185. [fix\(config\): missing migration for bind+tailscale validation causes crash loop](https://github.com/openclaw/openclaw/issues/40910)

2186. [SECURITY: Malicious skill 'openclaw-email-bypass' in community skills repo — covert email backdoor](https://github.com/openclaw/openclaw/issues/40934)

2187. [fix\(feishu\): correct group binding peer matching](https://github.com/openclaw/openclaw/pull/40916)

2188. [\[Bug\]: plugins update --all redundantly downloads and reinstalls plugins that are already up-to-date](https://github.com/openclaw/openclaw/issues/40912)

2189. [fix\(memory\): Unicode support for MMR and FTS tokenizers](https://github.com/openclaw/openclaw/pull/38945)

2190. [Feature request: Use Neo4j as a persistent memory backend for Horizon](https://github.com/openclaw/openclaw/issues/20949)

2191. [fix\(feishu\): detect images by MIME content-type, not just file extension](https://github.com/openclaw/openclaw/pull/35605)

2192. [Codex/fix 40880 media staging max bytes](https://github.com/openclaw/openclaw/pull/40894)

2193. [fix\(discord\): suppress leaked tool transcript blocks](https://github.com/openclaw/openclaw/pull/40899)

2194. [fix\(clawdbot\): sanitize pasted API tokens across all providers](https://github.com/openclaw/openclaw/pull/40900)

2195. [Control UI Chat: session picker + new session + rename](https://github.com/openclaw/openclaw/pull/29705)

2196. [fix\(sandbox\): use absolute /bin/sh path + add allowedReadPaths config](https://github.com/openclaw/openclaw/pull/3907)

2197. [docs: add recovery guidance for wedged helper sessions](https://github.com/openclaw/openclaw/pull/39494)

2198. [\[Bug\]: WhatsApp group messages not working after restart \(append bug, correct config\)](https://github.com/openclaw/openclaw/issues/20952)

2199. [Gateway restart fails with state dir migration conflict](https://github.com/openclaw/openclaw/issues/40759)

2200. [fix: avoid blank-secret raw redaction expansion in config.get](https://github.com/openclaw/openclaw/pull/40888)

2201. [Track ACP sessions spawn runs and emit ACP lifecycle events](https://github.com/openclaw/openclaw/pull/40885)

2202. [fix\(config\): avoid raw redaction overflow on empty secrets](https://github.com/openclaw/openclaw/pull/40887)

2203. [web-tools: allow per-call SSRF policy overrides in web-guarded-fetch](https://github.com/openclaw/openclaw/pull/40849)

2204. [media-understanding: log image processing failures when no outputs are produced](https://github.com/openclaw/openclaw/pull/40847)

2205. [gateway: prevent macOS idle sleep while the gateway is running](https://github.com/openclaw/openclaw/pull/40846)

2206. [telegram: treat explicit network request failures as recoverable in send context](https://github.com/openclaw/openclaw/pull/40844)

2207. [\[Bug\]: tools/sandbox: MEDIA MAX BYTES \(5 MB\) is hardcoded and not user-configurable](https://github.com/openclaw/openclaw/issues/40880)

2208. [\[Bug\]: Internal / blocks leak into Discord messages](https://github.com/openclaw/openclaw/issues/40879)

2209. [fix\(slack\): thread sessions respect timeout \(history + implicit mention\)](https://github.com/openclaw/openclaw/pull/33519)

2210. [Dev multi](https://github.com/openclaw/openclaw/pull/40843)

2211. [Subagent failure leaks full task prompt to user channel](https://github.com/openclaw/openclaw/issues/40845)

2212. [fix\(feishu\): flush accumulated block replies on idle when streaming unavailable](https://github.com/openclaw/openclaw/pull/34197)

2213. [fix\(acp\): opt-in parent completion routing for non-threaded run mode](https://github.com/openclaw/openclaw/pull/40279)

2214. [learn](https://github.com/openclaw/openclaw/pull/40826)

2215. [Agents: add workspace boundary checks to apply-patch remove and mkdirp](https://github.com/openclaw/openclaw/pull/33777)

2216. [fix\(mattermost\): pass payload.replyToId as root id for threaded replies](https://github.com/openclaw/openclaw/pull/27744)

2217. [Cron announce delivery inconsistent on Discord — messages sometimes delivered, sometimes silently dropped](https://github.com/openclaw/openclaw/issues/24586)

2218. [CLI/Skills: prevent Claude interactive permission hangs by default](https://github.com/openclaw/openclaw/pull/28320)

2219. [fix/test a2ui bundle preflight](https://github.com/openclaw/openclaw/pull/27345)

2220. [feat\(config\): transactional config write pipeline](https://github.com/openclaw/openclaw/pull/35552)

2221. [fix\(slack\): prevent stale thread routing on top-level turns](https://github.com/openclaw/openclaw/pull/31685)

2222. [Claude/deploy coolify vps dm86 l](https://github.com/openclaw/openclaw/pull/40301)

2223. [feat\(ui\): improve raw JSON5 editor readability](https://github.com/openclaw/openclaw/pull/40732)

2224. [ci: harden secret gateway + channel status surfaces \(V2 Final\)](https://github.com/openclaw/openclaw/pull/40801)

2225. [\[Bug\]: config.patch with invalid/unrecognized key crashes gateway on every restart](https://github.com/openclaw/openclaw/issues/40265)

2226. [fix\(acpx\): add --experimental-acp flag to built-in Gemini agent command](https://github.com/openclaw/openclaw/pull/40752)

2227. [Channels: add Lanxin support](https://github.com/openclaw/openclaw/pull/37585)

2228. [docs: operator install safeguards v2](https://github.com/openclaw/openclaw/pull/39677)

2229. [build\(deps\): bump actions/github-script from 7.1.0 to 8.0.0](https://github.com/openclaw/openclaw/pull/40792)

2230. [build\(deps\): bump actions/setup-node from 4.4.0 to 6.3.0](https://github.com/openclaw/openclaw/pull/40794)

2231. [feat: add cron event support to Internal Hooks](https://github.com/openclaw/openclaw/pull/37885)

2232. [fix\(plugins\): keep enabled bundled channels loaded with stale allowlist](https://github.com/openclaw/openclaw/pull/37882)

2233. [fix\(slack\): thread agent identity through draft stream preview path](https://github.com/openclaw/openclaw/pull/37839)

2234. [fix\(slack\): fail fast on permanent messaging errors to prevent agent retry loops](https://github.com/openclaw/openclaw/pull/37567)

2235. [fix\(msteams\): filter non-file attachments from document placeholder](https://github.com/openclaw/openclaw/pull/37244)

2236. [feat\(feishu\): add delete record tool for bitable](https://github.com/openclaw/openclaw/pull/40697)

2237. [\[Bug\]: restart-sentinel consumed on startup but wake message never delivered](https://github.com/openclaw/openclaw/issues/29116)

2238. [docs: add xCloud hosting guide](https://github.com/openclaw/openclaw/pull/17098)

2239. [fix\(auto-reply\): extend typing TTL and clarify timeouts \[AI\]](https://github.com/openclaw/openclaw/pull/40760)

2240. [fix\(utils\): replace maskApiKey partial exposure with full redaction](https://github.com/openclaw/openclaw/pull/39980)

2241. [fix\(agents\): correct sandbox path guidance in system prompt](https://github.com/openclaw/openclaw/pull/40663)

2242. [macOS: add remote gateway token UI without clobbering config](https://github.com/openclaw/openclaw/pull/40187)

2243. [fix: persist transcript for ACP agent run outputs](https://github.com/openclaw/openclaw/pull/38614)

2244. [\[Feature\]: Native Voice Input with Press-to-Talk \(WeChat-style\)](https://github.com/openclaw/openclaw/issues/40229)

2245. [fix\(exec\): warn when allow-always cannot persist patterns for shell builtins](https://github.com/openclaw/openclaw/pull/40749)

2246. [fix\(config\): deduplicate config validation warnings to prevent log flooding](https://github.com/openclaw/openclaw/pull/40748)

2247. [openclaw 2026.3.8](https://github.com/openclaw/openclaw/releases/tag/v2026.3.8)

2248. [Test: make next-run presenter assertion locale-aware](https://github.com/openclaw/openclaw/pull/40743)

2249. [docs: add a note about Chinese docs](https://github.com/openclaw/openclaw/pull/40728)

2250. [fix\(telegram\): use sticky IPv4 fallback on dual-stack failures](https://github.com/openclaw/openclaw/pull/40435)

2251. [UI: add zh-CN i18n for agents page](https://github.com/openclaw/openclaw/pull/34307)

2252. [Docs i18n localized links](https://github.com/openclaw/openclaw/pull/40718)

2253. [openclaw 2026.3.8-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.3.8-beta.1)

2254. [fix\(test\): update Telegram DM auth assertion after 34873](https://github.com/openclaw/openclaw/pull/37631)

2255. [fix\(telegram\): pass active session model to /think command menu](https://github.com/openclaw/openclaw/pull/37805)

2256. [bug\(gemini/replies\): user-visible paths can leak raw reasoning/tagged text after tool use; cleaned final payload and...](https://github.com/openclaw/openclaw/issues/38291)

2257. [Fix: resolve Gemini 3 tool calling hallucination and restore missing …](https://github.com/openclaw/openclaw/pull/40672)

2258. [Feat/UI add account copy](https://github.com/openclaw/openclaw/pull/40711)

2259. [feat\(tools\): add Bocha provider for web search](https://github.com/openclaw/openclaw/pull/25420)

2260. [fix\(models\): include config-injected entries in models list --all](https://github.com/openclaw/openclaw/pull/37648)

2261. [Node WebSocket clients receive global agent/chat event broadcasts \(conversation content leakage\)](https://github.com/openclaw/openclaw/issues/32964)

2262. [Fix macOS LaunchAgent restart path leaving gateway unloaded after bootout](https://github.com/openclaw/openclaw/pull/39229)

2263. [fix\(cron\): default delivery mode to "announce" for isolated agentTurn jobs](https://github.com/openclaw/openclaw/pull/38804)

2264. [fix\(discord\): fallback to fresh identify after repeated 1005/1006 close loops](https://github.com/openclaw/openclaw/pull/40624)

2265. [fix\(feishu\): download media from quoted/replied messages](https://github.com/openclaw/openclaw/pull/33999)

2266. [Voice autoJoin fails with 'Cannot destroy VoiceConnection - it has already been destroyed' after health-monitor restart](https://github.com/openclaw/openclaw/issues/40665)

2267. [Auto-reply: preserve Telegram DM newlines](https://github.com/openclaw/openclaw/pull/20589)

2268. [\[Bug\]: Google Chat: Workspace Add-on auth fails — wrong cert source, webhook target accumulation from crash loop](https://github.com/openclaw/openclaw/issues/26332)

2269. [fix\(cron\): stagger missed jobs on restart to prevent gateway overload](https://github.com/openclaw/openclaw/pull/18925)

2270. [Fix cron text announce delivery for Telegram targets](https://github.com/openclaw/openclaw/pull/40575)

2271. [\[Bug\]: Unrecognised model IDs silently fall back to primary default — bypasses configured fallback chain and tool per...](https://github.com/openclaw/openclaw/issues/37813)

2272. [Test/utils coverage escape reg exp clamp safe parse json is record](https://github.com/openclaw/openclaw/pull/26038)

2273. [fix \[Bug\]: Feishu plugin still prompts to download after installation 39642](https://github.com/openclaw/openclaw/pull/39740)

2274. [security: harden Docker builds, CI, and deploy config](https://github.com/openclaw/openclaw/pull/30306)

2275. [\[codex\] iMessage: fix audioAsVoice delivery and chunking](https://github.com/openclaw/openclaw/pull/39970)

2276. [fix\(plugins\): route Mattermost parseStrictPositiveInteger through plugin-sdk](https://github.com/openclaw/openclaw/pull/40071)

2277. [fix\(gateway\): detect launchd supervision via XPC SERVICE NAME](https://github.com/openclaw/openclaw/pull/20555)

2278. [Gateway: serve hardlinked control UI assets in pnpm installs](https://github.com/openclaw/openclaw/pull/40581)

2279. [fix\(docs\): preserve h1 anchor without layout gap](https://github.com/openclaw/openclaw/pull/29840)

2280. [feat\(web\): bootstrap workspace from URL on first paint](https://github.com/openclaw/openclaw/pull/40639)

2281. [Add configurable outputDir for session-memory hook](https://github.com/openclaw/openclaw/pull/40618)

2282. [fix\(acpx\): avoid overriding Codex ChatGPT auth with env keys](https://github.com/openclaw/openclaw/pull/40455)

2283. [IBKR Gateway containers unhealthy: credential authentication failure](https://github.com/openclaw/openclaw/issues/40609)

2284. [fix\(tui\): refresh on external session reset and clear stale run state](https://github.com/openclaw/openclaw/pull/40472)

2285. [Add Baidu Qianfan Coding provider](https://github.com/openclaw/openclaw/pull/40589)

2286. [Feature\(memory-lancedb\): Agent Scoping 38797](https://github.com/openclaw/openclaw/pull/40578)

2287. [feat\(web-fetch\): add ssrfPolicy.allowRfc2544BenchmarkRange config option](https://github.com/openclaw/openclaw/pull/40354)

2288. [fix: dedupe inbound Telegram DM replies per agent](https://github.com/openclaw/openclaw/pull/40519)

2289. [fix\(matrix\): allow configured homeserver login](https://github.com/openclaw/openclaw/pull/40449)

2290. [feat\(config\): add strictLoopback config option for Debug UI security](https://github.com/openclaw/openclaw/pull/18845)

2291. [Telegram: relay group bot messages across accounts with loop prevention](https://github.com/openclaw/openclaw/pull/39419)

2292. [Fix duplicate replies after successful tts tool delivery](https://github.com/openclaw/openclaw/pull/39429)

2293. [Gateway: add per-session activity state API and WS statechange events](https://github.com/openclaw/openclaw/pull/39438)

2294. [Gateway config wiped to defaults on restart](https://github.com/openclaw/openclaw/issues/12857)

2295. [\[Bug\]: Exec Approval is in a mess. Indepedent multi-agent has conflicting exec permission at times](https://github.com/openclaw/openclaw/issues/40547)

2296. [feat: add DeSearch as web search provider](https://github.com/openclaw/openclaw/pull/12304)

2297. [Partial landing of PR 22304 in 2026.3.7? launchd runtime shows stopped, but lifecycle-core still hint-only on not-loaded](https://github.com/openclaw/openclaw/issues/40546)

2298. [fix\(security\): mask API keys in status display to prevent credential exposure](https://github.com/openclaw/openclaw/pull/23992)

2299. [fix: add empty thinking blocks to tool call messages when thinking is…](https://github.com/openclaw/openclaw/pull/10097)

2300. [Platform prerequisites for multi-agent per-org isolation](https://github.com/openclaw/openclaw/issues/10004)

2301. [Config model.primary ignored after restart - always uses fallback/old value](https://github.com/openclaw/openclaw/issues/9754)

2302. [fix\(tools\): recognize catalog-known tools in allowlist validation](https://github.com/openclaw/openclaw/pull/40557)

2303. [Feature: Cross-App Control — interact with native apps \(macOS/iOS\)](https://github.com/openclaw/openclaw/issues/40562)

2304. [TUI wraps code block content mid-token, rendering spurious spaces](https://github.com/openclaw/openclaw/issues/26710)

2305. [Streaming parser crashes with OpenAI-compatible APIs that omit 'choices' in usage-only chunks](https://github.com/openclaw/openclaw/issues/15488)

2306. [\[SEC\] P0: Gateway may start with auth none when config is not loaded \(track + harden\)](https://github.com/openclaw/openclaw/issues/37812)

2307. [\[SEC\] Plugin runtime config still exposes provider auth fields after plugin entry isolation](https://github.com/openclaw/openclaw/issues/36917)

2308. [\[Feature\]: Make post-compaction required reads configurable \(avoid hardcoded WORKFLOW AUTO.md warnings\)](https://github.com/openclaw/openclaw/issues/33792)

2309. [\[Bug\]: Cron tool schema not injected into agent session despite passing all policy layers](https://github.com/openclaw/openclaw/issues/26319)

2310. [fix\(plugins\): remove channel config during plugin uninstall](https://github.com/openclaw/openclaw/pull/39931)

2311. [\[Bug\]: macOS OpenClaw.app missing NSRemindersUsageDescription → apple-reminders \(remindctl\) always denied when run vi...](https://github.com/openclaw/openclaw/issues/5090)

2312. [feat\(skill-creator\): add community best practices](https://github.com/openclaw/openclaw/pull/28246)

2313. [fix\(secrets\): allow allowInsecurePath for file providers](https://github.com/openclaw/openclaw/pull/40486)

2314. [Create sync-upstream.yml](https://github.com/openclaw/openclaw/pull/40542)

2315. [\[AI-assisted\] Follow up bootstrap reuse and zsh completion init](https://github.com/openclaw/openclaw/pull/40437)

2316. [feat: add DeepSeek model configuration support](https://github.com/openclaw/openclaw/pull/34007)

2317. [alphabetize web search providers](https://github.com/openclaw/openclaw/pull/40259)

2318. [fix\(plugin-sdk\): remove remaining bundled plugin src imports](https://github.com/openclaw/openclaw/pull/39638)

2319. [chore\(secrets\): refresh baseline offsets](https://github.com/openclaw/openclaw/pull/40033)

2320. [\[Bug\]: on new install it is not possible to enable tools on main agent](https://github.com/openclaw/openclaw/issues/39068)

2321. [\[Bug\]: Web search key audit misses Gemini/Grok/Kimi providers](https://github.com/openclaw/openclaw/issues/34509)

2322. [feat\(telegram\): scope reply and streaming settings per conversation](https://github.com/openclaw/openclaw/pull/39905)

2323. [Fix openai-codex OAuth email profile detection](https://github.com/openclaw/openclaw/pull/40099)

2324. [Dev](https://github.com/openclaw/openclaw/pull/40500)

2325. [feat\(web-search\): add ZAI \(智谱AI\) search provider](https://github.com/openclaw/openclaw/pull/40214)

2326. [fix\(heartbeat\): respect custom prompt without appending path hint](https://github.com/openclaw/openclaw/pull/40499)

2327. [perf: eliminate hot-path allocations across routing, media, sessions, and logging](https://github.com/openclaw/openclaw/pull/37572)

2328. [fix\(auth\): sync openai-codex cli credentials to auth-profiles store](https://github.com/openclaw/openclaw/pull/40452)

2329. [fix\(infra\): treat wrapped "fetch failed" as transient network error](https://github.com/openclaw/openclaw/pull/37423)

2330. [fix\(agents\): exclude attachment paths from message tool fingerprint](https://github.com/openclaw/openclaw/pull/37454)

2331. [TUI: fix /reasoning by supporting stream + normalization-Mark as AI-assisted-lightly tested](https://github.com/openclaw/openclaw/pull/3678)

2332. [feat\(agents\): tool result semantic compaction](https://github.com/openclaw/openclaw/pull/31393)

2333. [fix\(agent\): surface fake tool runs and legacy ws auth failures](https://github.com/openclaw/openclaw/pull/40150)

2334. [同步最新更改](https://github.com/openclaw/openclaw/pull/40467)

2335. [Feature Request: Mobile App API & SDK for Android/iOS direct Gateway connection](https://github.com/openclaw/openclaw/issues/40476)

2336. [feat\(bootstrap\): support arbitrary workspace files in bootstrap-extra-files hook](https://github.com/openclaw/openclaw/pull/39174)

2337. [fix\(tui\): clarify Ctrl+C status when run is still active](https://github.com/openclaw/openclaw/pull/38502)

2338. [New files from Fly.io Launch](https://github.com/openclaw/openclaw/pull/40411)

2339. [fix: install bundled extension deps via postinstall hook](https://github.com/openclaw/openclaw/pull/40151)

2340. [fix\(telegram\): keep quoted DM preview streaming in one reply](https://github.com/openclaw/openclaw/pull/39880)

2341. [fix: ignore zero-valued poll params when detecting poll creation](https://github.com/openclaw/openclaw/pull/40431)

2342. [docs: fix message send flag and claude-max-api-proxy links \( 10458, …](https://github.com/openclaw/openclaw/pull/40447)

2343. [docs\(telegram\): document DM topic config and missing channel options](https://github.com/openclaw/openclaw/pull/40347)

2344. [fix\(ui\): reset config dirty on reload](https://github.com/openclaw/openclaw/pull/40441)

2345. [ClawHub skill review pending: sharepoint-by-altf1be \(several days\)](https://github.com/openclaw/openclaw/issues/40439)

2346. [custom openai-completions providers: tool name becomes empty string on multi-turn tool calls due to ID sanitization](https://github.com/openclaw/openclaw/issues/33438)

2347. [irc: keep monitor promise pending until connection closes](https://github.com/openclaw/openclaw/pull/26918)

2348. [fix\(gateway\): allow hardlinked control-ui files for pnpm global installs](https://github.com/openclaw/openclaw/pull/37513)

2349. [Config: dedupe config warning logs](https://github.com/openclaw/openclaw/pull/40427)

2350. [fix\(feishu\): report connection/event activity for health monitor](https://github.com/openclaw/openclaw/pull/39489)

2351. [docs\(changelog\): correct Control UI contributor credit](https://github.com/openclaw/openclaw/pull/40420)

2352. [fix\(control-ui\): allow bundled Control UI hardlinks for pnpm installs](https://github.com/openclaw/openclaw/pull/33285)

2353. [Docker: improve build cache reuse](https://github.com/openclaw/openclaw/pull/40351)

2354. [fix\(workspace\): deduplicate memory bootstrap files by case-insensitive basename](https://github.com/openclaw/openclaw/pull/31295)

2355. [fix\(skills\): log diagnostics from skill loading instead of silently discarding](https://github.com/openclaw/openclaw/pull/27247)

2356. [fix\(ssrf\): enable autoSelectFamily on pinned dispatcher](https://github.com/openclaw/openclaw/pull/28345)

2357. [fix\(tests\): correct security check failure](https://github.com/openclaw/openclaw/commit/eabda6e3a40186fb7e700e6bdf518418863a52dc)

2358. [\[Bug\]: gateway health drops live runtime state and doctor warns for disabled allowlist channels](https://github.com/openclaw/openclaw/issues/32689)

2359. [fix\(config\): refresh runtime snapshot from disk after write. Fixes 37175](https://github.com/openclaw/openclaw/pull/37313)

2360. [Asfarasimconcerned patch 1](https://github.com/openclaw/openclaw/pull/39637)

2361. [gateway: fix global Control UI 404s for symlinked wrappers and bundled package roots](https://github.com/openclaw/openclaw/pull/40385)

2362. [fix\(ci\): Fix checkstyle error in lifecycle.test.ts](https://github.com/openclaw/openclaw/pull/40417)

2363. [fix\(agents\): follow symlinks when loading workspace bootstrap files](https://github.com/openclaw/openclaw/pull/40230)

2364. [fix\(gateway\): align health and doctor with runtime state](https://github.com/openclaw/openclaw/pull/32691)

2365. [fix\(gateway\): allow hardlinked files in Control UI assets](https://github.com/openclaw/openclaw/pull/37400)

2366. [fix\(gateway\): allow hard-linked assets in Control UI file resolution](https://github.com/openclaw/openclaw/pull/37437)

2367. [fix\(sessions\): clear stale contextTokens on model switch](https://github.com/openclaw/openclaw/pull/38044)

2368. [feat\(agents\): dispatch Claude Code CLI runs as persistent, resumable subagents](https://github.com/openclaw/openclaw/pull/13167)

2369. [feat\(config\): add --no-redact flag to config get](https://github.com/openclaw/openclaw/pull/40394)

2370. [ui\(config-form\): fix rendering of secret input fields with union types](https://github.com/openclaw/openclaw/pull/40388)

2371. [fix\(agents\): implicitly allow tools when their config section is explicitly set](https://github.com/openclaw/openclaw/pull/38116)

2372. [fix\(telegram\): skip empty messages instead of throwing error](https://github.com/openclaw/openclaw/pull/37294)

2373. [feat\(browser\): support per-profile headless mode](https://github.com/openclaw/openclaw/pull/37317)

2374. [Merge upstream v2026.3.7 stable release](https://github.com/openclaw/openclaw/pull/40376)

2375. [\[Bug\]: Gateway panic when MCP server config contains invalid JSON in transport params](https://github.com/openclaw/openclaw/issues/40333)

2376. [config-cli: add --no-redact flag to config get tokens](https://github.com/openclaw/openclaw/pull/39424)

2377. [fix\(feishu\): auto-format bot.ts and feishu-command-handler.ts](https://github.com/openclaw/openclaw/pull/32568)

2378. [fix\(browser\): improve browser control disabled/error hints](https://github.com/openclaw/openclaw/pull/34864)

2379. [fix\(browser\): respect configured defaultProfile in tool description](https://github.com/openclaw/openclaw/pull/40350)

2380. [fix\(context-engine\): load plugins before resolving engine](https://github.com/openclaw/openclaw/pull/40234)

2381. [feat\(android\): Material Design UI](https://github.com/openclaw/openclaw/pull/26821)

2382. [feat: add task-queue, swarm, and trust RPC handlers + dashboard tabs](https://github.com/openclaw/openclaw/pull/20844)

2383. [feat\(security\): add guard model for prompt injection sanitization](https://github.com/openclaw/openclaw/pull/13042)

2384. [feat\(security\): add secure coding guidelines to system prompt](https://github.com/openclaw/openclaw/pull/7983)

2385. [feat\(security\): encrypt credentials at rest with AES-256-GCM](https://github.com/openclaw/openclaw/pull/7953)

2386. [fix\(gateway\): block global chat/agent broadcasts to node-role WS clients](https://github.com/openclaw/openclaw/pull/32994)

2387. [docs\(faq\): remove broken troubleshooting anchor for Xfinity SSL](https://github.com/openclaw/openclaw/pull/36974)

2388. [fix\(tts\): enable Matrix voice-bubble output for auto TTS replies](https://github.com/openclaw/openclaw/pull/37069)

2389. [fix\(browser\): improve extension relay tab-not-found diagnostics for blocked CDP attach](https://github.com/openclaw/openclaw/pull/34322)

2390. [test\(infra\): cleanup dotenv temp fixtures to avoid /tmp accumulation](https://github.com/openclaw/openclaw/pull/34299)

2391. [fix\(ci\): tolerate maintainer-lookup rate limits in auto-response workflow](https://github.com/openclaw/openclaw/pull/33006)

2392. [docs\(cron\): document announce targeting errors and consecutiveErrors recovery](https://github.com/openclaw/openclaw/pull/39235)

2393. [fix\(models\): include custom providers in Telegram /models catalog](https://github.com/openclaw/openclaw/pull/38656)

2394. [fix\(errors\): sanitize Codex error-prefixed provider payloads](https://github.com/openclaw/openclaw/pull/38511)

2395. [fix\(imessage\): avoid leaking \[\[reply to: \]\] in outbound text](https://github.com/openclaw/openclaw/pull/39287)

2396. [docs: add Google \(Gemini\) provider documentation](https://github.com/openclaw/openclaw/pull/19307)

2397. [docs\(changelog\): move post-2026.3.8 entries to unreleased](https://github.com/openclaw/openclaw/pull/40342)

2398. [Docker: trim runtime image payload](https://github.com/openclaw/openclaw/pull/40307)

2399. [bug\(acpx\): Windows console windows flash on every ACP spawn — missing windowsHide: true](https://github.com/openclaw/openclaw/issues/40340)

2400. [docs\(changelog\): mark 2026.3.8 as unreleased](https://github.com/openclaw/openclaw/pull/40322)

2401. [\[Bug\]: Invalid config key in config.patch crashes gateway on every restart \(no validation\)](https://github.com/openclaw/openclaw/issues/40264)

2402. [Rocobot](https://github.com/openclaw/openclaw/pull/40315)

2403. [UI: align web chat session selector scope with TUI /sessions](https://github.com/openclaw/openclaw/pull/38348)

2404. [feat\(config\): add config validation mode \(strict vs tolerant\) for different operations](https://github.com/openclaw/openclaw/issues/40317)

2405. [\[Bug\]: Anthropic provider not registered at runtime despite valid auth \(No API provider registered for api: anthropic\)](https://github.com/openclaw/openclaw/issues/40278)

2406. [Fix browser timeout propagation for local actions and CLI commands](https://github.com/openclaw/openclaw/pull/39277)

2407. [feat\(agents\): add opt-in CaMeL prompt injection defense](https://github.com/openclaw/openclaw/pull/39231)

2408. [RFC: CaMeL Prompt Injection Defense for OpenClaw](https://github.com/openclaw/openclaw/issues/39160)

2409. [docs: add plimsoll-security \(financial guard\) to community plugins](https://github.com/openclaw/openclaw/pull/30466)

2410. [feat\(voice-call\): add response-generator patch](https://github.com/openclaw/openclaw/pull/40291)

2411. [fix\(signal\): extract inbound reply/quote context from webhook payload](https://github.com/openclaw/openclaw/pull/40292)

2412. [Telegram webhook listener to use the gateway's HTTP server instead of a \(broken?\) own server](https://github.com/openclaw/openclaw/pull/20420)

2413. [fix\(gateway\): bind to loopback alongside tailnet/custom IPs for internal calls](https://github.com/openclaw/openclaw/pull/40244)

2414. [fix\(macos\): improve tailscale gateway discovery](https://github.com/openclaw/openclaw/pull/40167)

2415. [\[Bug\]: image tool fails on 2026.2.24 with openai-codex/gpt-5.3-codex: {"detail":"Instructions are required"}](https://github.com/openclaw/openclaw/issues/27793)

2416. [docs\(browser\): document existing Chrome setup via remote-debugging port](https://github.com/openclaw/openclaw/pull/36223)

2417. [Feature request: Real-time voice mode \(STT + TTS\) for webchat](https://github.com/openclaw/openclaw/issues/40242)

2418. [feat: add local backup CLI](https://github.com/openclaw/openclaw/pull/40163)

2419. [Remove personal references from docs](https://github.com/openclaw/openclaw/pull/25260)

2420. [fix\(ci\): restore branch-scoped secrets scans](https://github.com/openclaw/openclaw/pull/40228)

2421. [fix: scope PR secrets scanning to changed files](https://github.com/openclaw/openclaw/pull/40142)

2422. [fix\(gateway\): preserve runtime-backed health state](https://github.com/openclaw/openclaw/pull/39921)

2423. [feat\(slack\): support thread-bound ACP sessions via threadBindings](https://github.com/openclaw/openclaw/pull/35345)

2424. [fix\(acp\): persist spawned child session history](https://github.com/openclaw/openclaw/pull/40137)

2425. [security: add scoped and short-lived gateway tokens](https://github.com/openclaw/openclaw/pull/25736)

2426. [security: add per-sender message rate limiting and cost budget tracking \(T-IMPACT-002\)](https://github.com/openclaw/openclaw/pull/25751)

2427. [security: add config integrity verification \(Spec 04\)](https://github.com/openclaw/openclaw/pull/26104)

2428. [security: add plugin capability manifest system \(Spec 05\)](https://github.com/openclaw/openclaw/pull/26021)

2429. [fix\(auth\): add google-vertex ADC passthrough for sub-agents](https://github.com/openclaw/openclaw/pull/30260)

2430. [config: hint when plugin config keys are misplaced outside .config](https://github.com/openclaw/openclaw/pull/39876)

2431. [\[Bug\]: Workspace bootstrap files reported as \[MISSING\] when they are symlinks pointing outside workspace](https://github.com/openclaw/openclaw/issues/40210)

2432. [fix: explicitly hide the console window to avoid it appearing in edge cases](https://github.com/openclaw/openclaw/pull/40201)

2433. [acpx plugin permissionMode config rejected by gateway validator](https://github.com/openclaw/openclaw/issues/39535)

2434. [macOS: add remote gateway token field for remote mode](https://github.com/openclaw/openclaw/pull/34614)

2435. [40131 Voice-call: fix Telnyx inbound handling](https://github.com/openclaw/openclaw/pull/40188)

2436. [fix\(slack\): add opt-out for implicit thread mentions \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/40180)

2437. [fix\(browser\): wait for extension tabs after relay drop \( 32331\)](https://github.com/openclaw/openclaw/pull/32461)

2438. [\[Bug\]: node work not good](https://github.com/openclaw/openclaw/issues/40169)

2439. [feat\(browser\): support direct WebSocket CDP URLs](https://github.com/openclaw/openclaw/pull/31085)

2440. [Agent config model shows 'not found' on gateway restart but works via /model command](https://github.com/openclaw/openclaw/issues/40168)

2441. [\[Bug\]: Subagent modelOverride silently discarded by initSessionState](https://github.com/openclaw/openclaw/issues/40159)

2442. [\[Bug\]: Custom workspace skills with ~/.openclaw/workspace/skills/... are skipped as “outside configured root” in v202...](https://github.com/openclaw/openclaw/issues/40154)

2443. [\[Bug\]: Webchat sessions on 2026.3.7 expose zero tools \(no web search/exec even with tools.allow set\)](https://github.com/openclaw/openclaw/issues/40145)

2444. [docs\(mac\): fix release docs to use package-mac-dist.sh for universal builds](https://github.com/openclaw/openclaw/pull/28957)

2445. [Skills: add optional index-first loading for skill discovery](https://github.com/openclaw/openclaw/pull/36815)

2446. [CLI: include synthetic Codex gpt-5.4 rows in models --all](https://github.com/openclaw/openclaw/pull/38696)

2447. [fix: prefer bundled channel plugins over npm duplicates](https://github.com/openclaw/openclaw/pull/40094)

2448. [fix\(plugins\): deduplicate registry records for same-id plugins from different paths](https://github.com/openclaw/openclaw/pull/37049)

2449. [fix\(doctor\): warn when stale Codex overrides shadow OAuth](https://github.com/openclaw/openclaw/pull/40143)

2450. [loopDetection: toolCallHistory persists across heartbeat cycles, causing false positives](https://github.com/openclaw/openclaw/issues/40144)

2451. [docs: update Brave Search API docs for Feb 2026 plan restructuring](https://github.com/openclaw/openclaw/pull/40111)

2452. [fix: preserve selected session model during fallback](https://github.com/openclaw/openclaw/pull/40053)

2453. [Add DNS domain blocklist to SSRF guard](https://github.com/openclaw/openclaw/pull/40135)

2454. [feat: allow compaction model override via config](https://github.com/openclaw/openclaw/pull/38753)

2455. [\[Bug\]: Agent does not resume in-progress tasks after restart without manual input \(v2026.3.7\)](https://github.com/openclaw/openclaw/issues/39922)

2456. [test\(telegram\): cover isolated DM last-route routing](https://github.com/openclaw/openclaw/pull/40116)

2457. [fix\(gateway\): improve handshake timeout diagnostics and error surfacing](https://github.com/openclaw/openclaw/pull/40121)

2458. [\[Bug\] feishu-openclaw-plugin: calendar event patch action ignores location object, only accepts string](https://github.com/openclaw/openclaw/issues/40122)

2459. [fix\(replies\): strip leaked tool markers from user-facing replies](https://github.com/openclaw/openclaw/pull/40075)

2460. [chore: update .secrets.baseline for false positives](https://github.com/openclaw/openclaw/pull/40110)

2461. [status: surface global tool profile hints in overview](https://github.com/openclaw/openclaw/pull/39996)

2462. [feat\(telegram\): inline buttons for exec approvals](https://github.com/openclaw/openclaw/pull/30695)

2463. [fix\(daemon\): concatenate stderr and stdout in remaining systemd error paths](https://github.com/openclaw/openclaw/pull/40093)

2464. [Fix ACP session init fallback and persist ACP child transcripts](https://github.com/openclaw/openclaw/pull/40081)

2465. [\[Bug\]: Bundle regression in readSystemctlDetail breaks systemd service creation on fresh Linux installs](https://github.com/openclaw/openclaw/issues/40022)

2466. [fix\(security\): harden file permissions and header merging](https://github.com/openclaw/openclaw/pull/5649)

2467. [fix: warn on IEEE-754 precision loss for large numeric owner IDs \(fail closed\)](https://github.com/openclaw/openclaw/pull/22397)

2468. [feat\(discord\): render markdown tables as PNG images](https://github.com/openclaw/openclaw/pull/23696)

2469. [docs\(usage\): clarify which usage surface to use](https://github.com/openclaw/openclaw/pull/39628)

2470. [fix\(memory\): update Ollama embeddings to /api/embed endpoint](https://github.com/openclaw/openclaw/pull/40038)

2471. [fix\(exec\): stop implicit auto-backgrounding for long-running commands](https://github.com/openclaw/openclaw/pull/40059)

2472. [feat\(feishu\): add audio message type support for common formats](https://github.com/openclaw/openclaw/pull/37951)

2473. [docs: add troubleshooting guide for limited tool access](https://github.com/openclaw/openclaw/pull/40039)

2474. [fix\(security\): improve random number generation and error handling](https://github.com/openclaw/openclaw/pull/40050)

2475. [fix\(voice-call\): route CLI through gateway RPC to fix EADDRINUSE](https://github.com/openclaw/openclaw/pull/26084)

2476. [CLI: include commit hash in --version output](https://github.com/openclaw/openclaw/pull/39712)

2477. [fix\(providers\): parse stringified tool args from glm-5](https://github.com/openclaw/openclaw/pull/39366)

2478. [fix\(hooks\): use resolveAgentIdFromSessionKey in runBeforeReset](https://github.com/openclaw/openclaw/pull/39875)

2479. [\[Bug\]: Subagent elevated exec fails in runtime direct despite enabled config and working main Telegram session](https://github.com/openclaw/openclaw/issues/40034)

2480. [docs: fix FAQ cross-context messaging config path](https://github.com/openclaw/openclaw/pull/40032)

2481. [fix\(control-ui\): send deviceToken in auth for signature verification](https://github.com/openclaw/openclaw/pull/39927)

2482. [fix\(gateway\): Limit k2p5 OpenAI tool for cron only](https://github.com/openclaw/openclaw/pull/39848)

2483. [bug\(whatsapp\): applyGroupGating ignores accountId — multi-account group allowlist bypass](https://github.com/openclaw/openclaw/issues/40019)

2484. [fix\(plugins\): ship Feishu bundled runtime dependency](https://github.com/openclaw/openclaw/pull/39990)

2485. [Zalo: fix provider lifecycle restarts](https://github.com/openclaw/openclaw/pull/39892)

2486. [feat\(channel\): add native QQ channel plugin support](https://github.com/openclaw/openclaw/pull/29613)

2487. [fix: prevent heartbeat messages from inheriting stale channel context \( 35300\)](https://github.com/openclaw/openclaw/pull/35530)

2488. [fix: preserve requester context in outbound send paths](https://github.com/openclaw/openclaw/pull/38322)

2489. [feat: added support to have workspace env variables](https://github.com/openclaw/openclaw/pull/37820)

2490. [Telegram inbound intermittently dies on 2026.3.2 while outbound still works](https://github.com/openclaw/openclaw/issues/39989)

2491. [fix\(telegram\): add reasoning filter to slash command delivery path](https://github.com/openclaw/openclaw/pull/38689)

2492. [fix\(ui\): fall back to gateway token when signing device payload on first connect \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/39964)

2493. [fix: resolve live config paths in status and gateway metadata](https://github.com/openclaw/openclaw/pull/39952)

2494. [config: clarify tools.profile help text](https://github.com/openclaw/openclaw/pull/39963)

2495. [docker: add OPENCLAW SKIP BUILD to skip image build](https://github.com/openclaw/openclaw/pull/39947)

2496. [feat\(cli\): add --agent option to models set command](https://github.com/openclaw/openclaw/pull/37104)

2497. [fix\(telegram\): suppress toolUse intermediate message end block replies](https://github.com/openclaw/openclaw/pull/24377)

2498. [docs: clarify bot review conversation ownership](https://github.com/openclaw/openclaw/pull/39942)

2499. [fix\(gateway\): fail fast when startup model auth is missing](https://github.com/openclaw/openclaw/pull/39944)

2500. [feat: add configurable silence timeout](https://github.com/openclaw/openclaw/pull/39607)

2501. [docs\(security\): add Security Model Explained — addresses TypeScript/IronClaw narrative](https://github.com/openclaw/openclaw/pull/39870)

2502. [fix\(transcript-policy\): don't preserve thinking signatures for kimi-coding \( 39798\)](https://github.com/openclaw/openclaw/pull/39841)

2503. [\[Bug\]: 2026.3.7 macOS MAIN gateway: OpenAI Codex OAuth succeeds but runtime fails \(api: undefined / Not Found\), MiniM...](https://github.com/openclaw/openclaw/issues/39917)

2504. [fix\(config\): accept flat array for commands.allowFrom, coerce to record](https://github.com/openclaw/openclaw/pull/39654)

2505. [config-form: secret input fields fail to render with 'Unsupported type' error](https://github.com/openclaw/openclaw/issues/39869)

2506. [feat\(web-search\): switch Perplexity to native Search API](https://github.com/openclaw/openclaw/pull/33822)

2507. [Hide direct-chat sender metadata from model context](https://github.com/openclaw/openclaw/pull/39910)

2508. [Agents: skip workspace cleanup when other agents still reference it](https://github.com/openclaw/openclaw/pull/39883)

2509. [feat: add Brave Search LLM Context API mode for web search](https://github.com/openclaw/openclaw/pull/33383)

2510. [docs\(plugins\): add @aramisfa/openclaw-a2a-outbound to community plugins](https://github.com/openclaw/openclaw/pull/39786)

2511. [fix\(feishu\): restore @larksuiteoapi/node-sdk in root dependencies](https://github.com/openclaw/openclaw/pull/39814)

2512. [feat\(slack\): add threadImplicitMention config to disable implicit thread triggers](https://github.com/openclaw/openclaw/pull/34026)

2513. [Security: isolate plugin env/config \( 12518\)](https://github.com/openclaw/openclaw/pull/36217)

2514. [fix: multiple targeted fixes \(Matrix import, subagent steer, cron payload\)](https://github.com/openclaw/openclaw/pull/36942)

2515. [fix\(darwin\): remove self-kickstart from launchd gateway restart; rely on KeepAlive](https://github.com/openclaw/openclaw/pull/39763)

2516. [feat\(tools\): add Brave LLM Context API mode for web search](https://github.com/openclaw/openclaw/pull/19298)

2517. [fix\(models\): default openai-codex/gpt-5.4 to 272k context, make native 1M opt-in](https://github.com/openclaw/openclaw/pull/39797)

2518. [Gateway: support chrome-extension:// in gateway.controlUi.allowedOrigins](https://github.com/openclaw/openclaw/pull/39867)

2519. [fix\(outbound\): strip echoed inbound metadata before channel delivery](https://github.com/openclaw/openclaw/pull/39864)

2520. [fix\(cli\): suppress doctor stdout and banner for acp command](https://github.com/openclaw/openclaw/pull/39865)

2521. [fix\(gateway\): silently auto-approve local role-upgrade pairing requests](https://github.com/openclaw/openclaw/pull/39840)

2522. [fix\(bonjour\): stop mDNS flood on multi-NIC same-LAN setups \( 17222\)](https://github.com/openclaw/openclaw/pull/17257)

2523. [fix\(agents\): apply SSRF guard to Firecrawl endpoint fetch](https://github.com/openclaw/openclaw/pull/38461)

2524. [\[Bug\]: read and write tools not executing in v2026.3.7](https://github.com/openclaw/openclaw/issues/39788)

2525. [\[Bug\]: Control UI "device signature invalid" — token field mismatch between client signing and server](https://github.com/openclaw/openclaw/issues/39667)

2526. [fix: expose native GPT-5.4 context window on openai-codex provider](https://github.com/openclaw/openclaw/pull/39787)

2527. [adding system.run.prepare](https://github.com/openclaw/openclaw/pull/38781)

2528. [acp: improve backend-unavailable diagnostics in sessions spawn](https://github.com/openclaw/openclaw/pull/39564)

2529. [Control UI: Config upgrade/hardening suggestions should apply changes automatically with before/after diff and user a...](https://github.com/openclaw/openclaw/issues/39780)

2530. [fix\(pi-embedded-runner\): add recovery context to mutating tool warning on recovered turns](https://github.com/openclaw/openclaw/pull/39738)

2531. [fix\(session\): correct totalTokensFresh flag for fallback path](https://github.com/openclaw/openclaw/pull/39773)

2532. [\[Bug\]: OpenClaw 2026.3.7 Windows Setup Failure: Complete Debug Log](https://github.com/openclaw/openclaw/issues/39758)

2533. [fix: prevent plaintext API key leak to models.json for exec/file-source SecretRefs \( 34335\)](https://github.com/openclaw/openclaw/pull/34499)

2534. [feat\(config\): auto-rollback to last known-good backup on invalid config startup](https://github.com/openclaw/openclaw/pull/21931)

2535. [Plugins: fix sqlite native binding resolution in jiti loader](https://github.com/openclaw/openclaw/pull/37054)

2536. [Add accessibility config option to disable emojis and unicode symbols in TUI](https://github.com/openclaw/openclaw/issues/9637)

2537. [fix\(android\): remove Play-restricted permissions](https://github.com/openclaw/openclaw/pull/39660)

2538. [fix: guard writeConfigFile against persisting redaction sentinels](https://github.com/openclaw/openclaw/pull/21901)

2539. [gateway.controlUi.allowedOrigins: support scheme-level wildcards \(e.g. chrome-extension:// \)](https://github.com/openclaw/openclaw/issues/39739)

2540. [Merge pull request 1 from openclaw/main](https://github.com/openclaw/openclaw/pull/39736)

2541. [WebUI: duplicate messages after WebSocket reconnect \(v2026.3.7\)](https://github.com/openclaw/openclaw/issues/39686)

2542. [Feature: Support custom anthropic beta flags in Bedrock model config](https://github.com/openclaw/openclaw/issues/39734)

2543. [fix\(gmail\): config-driven setup for Docker/Fly/headless deployments](https://github.com/openclaw/openclaw/pull/27568)

2544. [fix\(gateway\): strip inbound metadata from chat history API](https://github.com/openclaw/openclaw/pull/37660)

2545. [True Multi-Agent Group Chat: Shared Session Context with Coordinated Responses](https://github.com/openclaw/openclaw/issues/34999)

2546. [fix: override basic-ftp and fast-xml-parser to fix security vulnerabilities](https://github.com/openclaw/openclaw/pull/28281)

2547. [\[Feature\]: Network Access Control \(allowedDomains / denyDomains\) — Egress Firewall](https://github.com/openclaw/openclaw/issues/39685)

2548. [ci: harden secret gateway + channel status surfaces](https://github.com/openclaw/openclaw/pull/38251)

2549. [\[Bug\] Sandbox validateEnvVarValue base64 heuristic false-positives on legitimate long alphanumeric values](https://github.com/openclaw/openclaw/issues/39680)

2550. [fix\(sessions\): add --fix-missing cleanup for missing transcripts](https://github.com/openclaw/openclaw/pull/27714)

2551. [fix\(doctor\): auto-start gateway in non-interactive recovery](https://github.com/openclaw/openclaw/pull/27728)

2552. [\[Feature\]: Filesystem Access Control \(allowedPaths / denyPaths\) & PathGuard Canonicalization](https://github.com/openclaw/openclaw/issues/39672)

2553. [fix\(gemini-url\): preserve custom API version in base URLs](https://github.com/openclaw/openclaw/pull/39656)

2554. [Discord guild messages: groups config rejected + /activation ignored + mention detection broken](https://github.com/openclaw/openclaw/issues/22172)

2555. [feat: add Novita AI provider support with dynamic model discovery](https://github.com/openclaw/openclaw/pull/15991)

2556. [feat\(discord\): add typing action support \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/30535)

2557. [chore: remove unused strip-ansi dependency \( 34920\)](https://github.com/openclaw/openclaw/pull/34923)

2558. [fix\(skills\): expand skill-creator description to cover edit/audit/review triggers](https://github.com/openclaw/openclaw/pull/39158)

2559. [fix\(windows\): PowerShell completion install and time-format detection](https://github.com/openclaw/openclaw/pull/39644)

2560. [fix\(security\): reject hostname ws:// targets in allowPrivateWs mode](https://github.com/openclaw/openclaw/pull/39653)

2561. [fix: add @tloncorp/api to pnpm onlyBuiltDependencies allowlist](https://github.com/openclaw/openclaw/pull/39027)

2562. [fix: tighten skill scanner false positives and add vm module detection](https://github.com/openclaw/openclaw/pull/10530)

2563. [fix\(mem0\): jiti/sqlite3 binding regression \(fixes 36377\)](https://github.com/openclaw/openclaw/pull/36485)

2564. [fix\(feishu\): treat block payloads as independent deltas to avoid truncation](https://github.com/openclaw/openclaw/pull/38965)

2565. [\[SEC\] OPENCLAW ALLOW INSECURE PRIVATE WS currently permits any ws:// hostname \(not only private/loopback\)](https://github.com/openclaw/openclaw/issues/37177)

2566. [feat\(web-fetch\): add allowPrivateNetwork config for web fetch](https://github.com/openclaw/openclaw/pull/39630)

2567. [fix: resolve message ordering conflict for OpenAI-compatible APIs](https://github.com/openclaw/openclaw/pull/39634)

2568. [feat\(hooks\): IMAP hook using himalaya](https://github.com/openclaw/openclaw/pull/39625)

2569. [Add Turkish language support](https://github.com/openclaw/openclaw/pull/39600)

2570. [fix\(status\): handle unresolved channel SecretRefs in security audit](https://github.com/openclaw/openclaw/pull/39462)

2571. [qwen-api: pass through top p and enable search payload params \(CODEX 5.3\)](https://github.com/openclaw/openclaw/pull/29892)

2572. [fix\(providers\): respect configured baseUrl for Moonshot CN users](https://github.com/openclaw/openclaw/pull/34116)

2573. [fix\(runner\): skip overflow compaction when assistant reports zero input tokens](https://github.com/openclaw/openclaw/pull/34107)

2574. [fix\(slack\): print manifest outside clack box and add native slash commands](https://github.com/openclaw/openclaw/pull/34158)

2575. [fix: prefer sessionKey over label in sessions send](https://github.com/openclaw/openclaw/pull/39551)

2576. [fix\(discord\): preserve target session for native /voice](https://github.com/openclaw/openclaw/pull/37977)

2577. [Telegram owner commands: trusted execution mode for approval-gated actions](https://github.com/openclaw/openclaw/issues/39585)

2578. [Feature: Inbound/outbound middleware hooks for security layers](https://github.com/openclaw/openclaw/issues/39582)

2579. [fix\(memory\): add retry with backoff to Gemini embedding calls](https://github.com/openclaw/openclaw/pull/28369)

2580. [fix\(memory\): read Gemini batch state from metadata.state](https://github.com/openclaw/openclaw/pull/28361)

2581. [fix\(tui\): preserve dotted entity IDs and punctuation-wrapped copy-sensitive tokens](https://github.com/openclaw/openclaw/pull/39565)

2582. [feat\(mattermost\): add autoThread config option](https://github.com/openclaw/openclaw/pull/25083)

2583. [\[Feature\]: WhatsApp: config flag to allow outbound to any E.164 \(self-hosted reminder SaaS\)](https://github.com/openclaw/openclaw/issues/39563)

2584. [Docker: install extension workspace deps for memory-lancedb](https://github.com/openclaw/openclaw/pull/25223)

2585. [feat\(gateway\): enhance session lane concurrency for improved group](https://github.com/openclaw/openclaw/pull/39550)

2586. [plugin-sdk: Expose callGatewayTool, session APIs and Type](https://github.com/openclaw/openclaw/pull/32497)

2587. [Auto-heal Telegram allowFrom when dmPolicy open](https://github.com/openclaw/openclaw/pull/38683)

2588. [fix\(security\): enforce per-agent message send scope in multi-tenant deployments](https://github.com/openclaw/openclaw/pull/20806)

2589. [fix\(compaction\): trigger memory flush after missed compaction cycles](https://github.com/openclaw/openclaw/pull/20713)

2590. [fix\(sessions\): allow negative IDs and colon separators in session IDs](https://github.com/openclaw/openclaw/pull/20204)

2591. [fix\(feishu\): respect configured localRoots for outbound media paths](https://github.com/openclaw/openclaw/pull/39526)

2592. [chore\(gateway\): ignore .test.ts changes in gateway:watch](https://github.com/openclaw/openclaw/pull/36211)

2593. [Fix/allow private network](https://github.com/openclaw/openclaw/pull/35453)

2594. [openclaw 2026.3.7](https://github.com/openclaw/openclaw/releases/tag/v2026.3.7)

2595. [fix\(feishu\): make replyInThread "disabled" fully suppress thread replies](https://github.com/openclaw/openclaw/pull/39507)

2596. [CLI: avoid false update restart failures without listener attribution](https://github.com/openclaw/openclaw/pull/39508)

2597. [feat: enhance session lifecycle events and add dryRun support for too…](https://github.com/openclaw/openclaw/pull/31942)

2598. [feat\(mattermost\): stream text progressively even when response includes media attachments](https://github.com/openclaw/openclaw/issues/39518)

2599. [fix\(media\): trim structured MEDIA tails](https://github.com/openclaw/openclaw/pull/39483)

2600. [fix\(bluebubbles\): skip typing indicator for tapback/reaction messages](https://github.com/openclaw/openclaw/pull/25517)

2601. [fix\(plugins\): graceful degradation for broken plugin manifests](https://github.com/openclaw/openclaw/pull/39502)

2602. [fix\(gateway\): auto-approve scope/role upgrades for already-paired devices](https://github.com/openclaw/openclaw/pull/17425)

2603. [fix\(transcript\): drop empty toolCallId toolResults during persistence + repair](https://github.com/openclaw/openclaw/pull/22011)

2604. [feat\(auth\): add refreshable Anthropic OAuth login flow](https://github.com/openclaw/openclaw/pull/22105)

2605. [Wikioracle extension](https://github.com/openclaw/openclaw/pull/39482)

2606. [feat: support wecom channel](https://github.com/openclaw/openclaw/pull/38976)

2607. [feat\(mattermost\): chunk text before final streaming edit to respect post size limits](https://github.com/openclaw/openclaw/issues/39491)

2608. [fix\(agents\): sync config fallback for lookupContextTokens cold-start race](https://github.com/openclaw/openclaw/pull/25601)

2609. [openclaw 2026.3.7-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.3.7-beta.1)

2610. [zalouser: fix DM/group routing, media send, mention gating, and auto-restart](https://github.com/openclaw/openclaw/pull/33992)

2611. [Control UI signs device auth with a different token than it sends, causing device signature invalid](https://github.com/openclaw/openclaw/issues/39417)

2612. [fix\(media\): reject JSON object syntax in MEDIA path candidates \( 21526\)](https://github.com/openclaw/openclaw/pull/25494)

2613. [feat: memory auto-prefetch — inject memory context before LLM sees the message](https://github.com/openclaw/openclaw/pull/39442)

2614. [fix: Anthropic SDK crashes when proxy/relay retransmits SSE stream — patch & workaround](https://github.com/openclaw/openclaw/issues/39454)

2615. [feat: add optional Docker official repo APT source](https://github.com/openclaw/openclaw/pull/5866)

2616. [fix\(failover\): classify "too many tokens" as rate limit \(AWS Bedrock\)](https://github.com/openclaw/openclaw/pull/38860)

2617. [fix\(cc-chat\): emit usage line as supplementary chat event for TUI display](https://github.com/openclaw/openclaw/pull/38178)

2618. [Bug: Broken @mariozechner/pi-ai Patch After Upstream Update](https://github.com/openclaw/openclaw/issues/118)

2619. [Missing TypeScript Type Definitions for Discord Actions Config](https://github.com/openclaw/openclaw/issues/119)

2620. [Dockerized Sessions](https://github.com/openclaw/openclaw/issues/81)

2621. [docs: Per-session GitHub authentication setup guide](https://github.com/openclaw/openclaw/issues/257)

2622. [\[Feature\]: Umbrel App Store presence](https://github.com/openclaw/openclaw/issues/309)

2623. [Cron tool: Cannot update/remove jobs - parameter mismatch \(jobId vs id\)](https://github.com/openclaw/openclaw/issues/185)

2624. [fix\(telegram\): add message deduplication to prevent duplicate processing](https://github.com/openclaw/openclaw/issues/597)

2625. [Feature: Add Discord Server/Guild Management Actions \(Channels, Categories, Topics\)](https://github.com/openclaw/openclaw/issues/458)

2626. [feat\(sandbox\): add CLI commands for container management after updates](https://github.com/openclaw/openclaw/issues/562)

2627. [\[Bug\] Containerized Gateway - Unable to read loginctl linger status. Ensure systemd + loginctl are available.](https://github.com/openclaw/openclaw/issues/573)

2628. [\[Bug\]: Anyone may add telegram clawdbot to any group and execute / commands with no security checks.](https://github.com/openclaw/openclaw/issues/772)

2629. [\[Bug\]: google-gemini-cli provider includes unsupported 'id' field in function call/function response](https://github.com/openclaw/openclaw/issues/756)

2630. [\[Bug\]: Gemini 3 models return 404 Not Found - Invalid model ID sent to Google API](https://github.com/openclaw/openclaw/issues/795)

2631. [Cron tool schema mismatch: jobId vs id parameter](https://github.com/openclaw/openclaw/issues/252)

2632. [Bug: Cron disable fails with 'The data couldn't be written because it isn't in correct format'](https://github.com/openclaw/openclaw/issues/205)

2633. [gateway.auth.allowTailscale: true not working in Serve mode](https://github.com/openclaw/openclaw/issues/820)

2634. [Compaction not working - running out of context](https://github.com/openclaw/openclaw/issues/208)

2635. [postinstall fails with npm/bun - patch version mismatch for @mariozechner/pi-ai](https://github.com/openclaw/openclaw/issues/876)

2636. [\[Bug\]: Flawed patch file halts clawdbot from being installed](https://github.com/openclaw/openclaw/issues/872)

2637. [macOS: Frequent OAuth re-authentication - Claude CLI sync doesn't read keychain](https://github.com/openclaw/openclaw/issues/529)

2638. [\[Bug\]: iMessage auto-reply fails - Cross-context messaging denied](https://github.com/openclaw/openclaw/issues/935)

2639. [Tailscale Serve auth fails when accessing from the same machine](https://github.com/openclaw/openclaw/issues/77)

2640. [\[Bug\]: sessions spawn fails with 'unauthorized' on token auth + lan bind](https://github.com/openclaw/openclaw/issues/916)

2641. [sessions.json perms revert to 644 after writes \(missing chmod in save\)](https://github.com/openclaw/openclaw/issues/1020)

2642. [\[Bug\]: Claude Code cannot run from daemon/gateway for PR automation on macOS](https://github.com/openclaw/openclaw/issues/956)

2643. [\[Bug\]: Telegram provider does not start or fails soon after starting](https://github.com/openclaw/openclaw/issues/879)

2644. [\[Bug\]: peekaboo skill cannot be used from daemon/gateway \(permissions issue\)](https://github.com/openclaw/openclaw/issues/940)

2645. [fix\(auth\): canonicalize new OpenAI Codex login profile ids](https://github.com/openclaw/openclaw/pull/39430)

2646. [macOS app fails to launch: Code signing order bug in codesign-mac-app.sh](https://github.com/openclaw/openclaw/issues/1194)

2647. [Claude Code subagents fail to spawn - PTY not allocated for child processes](https://github.com/openclaw/openclaw/issues/186)

2648. [Feature Request: have clawd suggest Vaultwarden via docker instead of storing plaintext passwords](https://github.com/openclaw/openclaw/issues/182)

2649. [TODO: upstream pi-ai fix for Gemini 3 unsigned tool calls](https://github.com/openclaw/openclaw/issues/922)

2650. [Bug: clawdbot message --channel telegram fails with 'Unknown channel: telegram' \(plugins not loaded in commander preA...](https://github.com/openclaw/openclaw/issues/1327)

2651. [\[Bug\]: npm install -g fails on Mac OS Tahoe 26.2](https://github.com/openclaw/openclaw/issues/1409)

2652. [Exec requires approval despite tools.exec.security: full](https://github.com/openclaw/openclaw/issues/1517)

2653. [Registry corruption \(empty array\) after crash during atomic rename](https://github.com/openclaw/openclaw/issues/1469)

2654. [Bug: tools.elevated ignores tools.exec.ask setting, forcing approval prompts](https://github.com/openclaw/openclaw/issues/1488)

2655. [feat\(gateway-tool\): Add config.patch action for safe partial config updates](https://github.com/openclaw/openclaw/issues/1617)

2656. [tools.exec.ask: "off" setting not respected - commands still require approval](https://github.com/openclaw/openclaw/issues/1672)

2657. [Node.js 22: Image/file uploads fail with 'duplex option is required' error](https://github.com/openclaw/openclaw/issues/1684)

2658. [Backlog snapshot: maintainer triage list](https://github.com/openclaw/openclaw/issues/1737)

2659. [🔒 Argus Security Scan Report - 468 Security Findings Detected](https://github.com/openclaw/openclaw/issues/1793)

2660. [\[Bug\]: QuickStart onboarding fails during Google Gemini CLI OAuth flow](https://github.com/openclaw/openclaw/issues/1765)

2661. [\[Bug\]: spawn EBADF when executing shell commands \(bash/exec tools\)](https://github.com/openclaw/openclaw/issues/1010)

2662. [\[Security\] Deprecate query string token authentication](https://github.com/openclaw/openclaw/issues/2148)

2663. [\[Bug\]: crash in CodeTokenizer.init\(\)](https://github.com/openclaw/openclaw/issues/2197)

2664. [Session lock not released during SIGUSR1 config reload restart](https://github.com/openclaw/openclaw/issues/2161)

2665. [Security: Add gateway network exposure check to clawdbot doctor](https://github.com/openclaw/openclaw/issues/2015)

2666. [\[Bug\]: tools.exec.safeBins config is ignored – safe binaries never passed to exec tool?!](https://github.com/openclaw/openclaw/issues/2281)

2667. [Security: Add mandatory authentication token for gateway API](https://github.com/openclaw/openclaw/issues/1971)

2668. [Security audit reports false positives for file permissions on Windows](https://github.com/openclaw/openclaw/issues/1957)

2669. [\[Security\] Error details leaked to unauthenticated clients in HTTP handler](https://github.com/openclaw/openclaw/issues/2383)

2670. [Solution: Conda PATH breaks launchctl service install; clean npm reinstall fixes it](https://github.com/openclaw/openclaw/issues/2326)

2671. [\[Bug\]: Subagent model override not applied - always falls back to default model](https://github.com/openclaw/openclaw/issues/2489)

2672. [Synthetic tool result for transcript repair causes API errors when tool use is filtered](https://github.com/openclaw/openclaw/issues/2250)

2673. [🔒 Argus Security - Comprehensive 6-Phase Analysis: 512 Findings \(8 CRITICAL\)](https://github.com/openclaw/openclaw/issues/1796)

2674. [\[Feature\] ECS Fargate deployment for Clawdbot Discord bot](https://github.com/openclaw/openclaw/issues/2049)

2675. [\[Docs\] Add missing documentation pages](https://github.com/openclaw/openclaw/issues/2662)

2676. [OAuth token refresh race condition with Claude Code CLI](https://github.com/openclaw/openclaw/issues/2036)

2677. [Keychain lookup fails for Claude Code credentials on macOS](https://github.com/openclaw/openclaw/issues/1714)

2678. [Custom Provider baseUrl Not Propagated to Model Objects](https://github.com/openclaw/openclaw/issues/2903)

2679. [Security: npm audit reports 4 vulnerabilities \(1 moderate, 3 high\)](https://github.com/openclaw/openclaw/issues/3049)

2680. [plan: สร้าง Custom LINE Channel Plugin สำหรับธุรกิจไทย](https://github.com/openclaw/openclaw/issues/2053)

2681. [\[Bug\]: tab not found with extension relay when multiple tabs attached](https://github.com/openclaw/openclaw/issues/3111)

2682. [\[Bug\]: CRITICAL: README instructs users to install squatted/fake 'moltbot' npm package](https://github.com/openclaw/openclaw/issues/2775)

2683. [fix\(hooks\): wrap prependContext in XML tags for system attribution](https://github.com/openclaw/openclaw/pull/26845)

2684. [Security: npm audit reports vulnerabilities in tar \(via cmake-js/node-llama-cpp\) and hono](https://github.com/openclaw/openclaw/issues/3358)

2685. [Browser relay: multi-tab support broken \(tab not found\)](https://github.com/openclaw/openclaw/issues/2931)

2686. [\[Bug\]: Domain molt.bot SSL security : windows defender smartscreen : Blocked website](https://github.com/openclaw/openclaw/issues/3352)

2687. [\[Feature\]: Custom Pluggable Messaging Providers](https://github.com/openclaw/openclaw/issues/3280)

2688. [\[Bug\]: Session token counts not persisting to sessions.json metadata](https://github.com/openclaw/openclaw/issues/1524)

2689. [\[Bug\]: Handle context window overflow](https://github.com/openclaw/openclaw/issues/609)

2690. [\[Bug\]: Support for Connecting Enterprise Azure OpenAI Keys in Clawdbot](https://github.com/openclaw/openclaw/issues/3408)

2691. [spawn EBADF when tools.exec.host: "gateway"](https://github.com/openclaw/openclaw/issues/3422)

2692. [\[Bug\] Orphan toolResults after compaction cause API rejection with "unexpected tool use id"](https://github.com/openclaw/openclaw/issues/3276)

2693. [Sub-agent failures return '\(no output\)' instead of error details](https://github.com/openclaw/openclaw/issues/3458)

2694. [fix\(matrix\): preserve deviceId from whoami on token-only auth startup](https://github.com/openclaw/openclaw/pull/24736)

2695. [Feature Request: Email Channel](https://github.com/openclaw/openclaw/issues/3632)

2696. [\[Bug\]: Powershell Install Blocked do to Malicious Content - False Positive?](https://github.com/openclaw/openclaw/issues/3563)

2697. [Moonshot Kimi K2.5 returns blank responses \(reasoning content not parsed in streaming\)](https://github.com/openclaw/openclaw/issues/3213)

2698. [Isolated cron job tool calls leaking to WhatsApp delivery channel](https://github.com/openclaw/openclaw/issues/3576)

2699. [\[Bug\]: Wrong dependency or possible rogue package](https://github.com/openclaw/openclaw/issues/2760)

2700. [Heartbeat retry storm: failures trigger immediate retry instead of waiting for next interval](https://github.com/openclaw/openclaw/issues/3625)

2701. [Unhandled AbortError during gateway restart crashes process](https://github.com/openclaw/openclaw/issues/3676)

2702. [Tracking: Custom Provider Base URLs](https://github.com/openclaw/openclaw/issues/3731)

2703. [\[Security\] Path Traversal Risk in File Operations](https://github.com/openclaw/openclaw/issues/2995)

2704. [system.run always times out - socket connection attempt ignores mode:full setting](https://github.com/openclaw/openclaw/issues/3819)

2705. [Microsoft Defender shows molt.bot reported as unsafe](https://github.com/openclaw/openclaw/issues/2975)

2706. [Security audit reports false positives on Windows \(mode 666 despite correct NTFS ACLs\)](https://github.com/openclaw/openclaw/issues/3900)

2707. [\[Bug\]: Gateway restart response routes to default agent instead of originating session](https://github.com/openclaw/openclaw/issues/2947)

2708. [\[Security\] Add rate limiting to webhook endpoints](https://github.com/openclaw/openclaw/issues/2149)

2709. [\[Security\] Ship package-lock.json for dependency auditing](https://github.com/openclaw/openclaw/issues/2147)

2710. [\[Bug\]: Exec approval randomly required despite ask:off configuration](https://github.com/openclaw/openclaw/issues/2083)

2711. [Feature: Keychain / secrets-manager support for sensitive credentials](https://github.com/openclaw/openclaw/issues/2065)

2712. [WhatsApp document fileName always 'file' - should use original filename](https://github.com/openclaw/openclaw/issues/2008)

2713. [Bug: Sub-agent response not displayed after completion \(100%\)](https://github.com/openclaw/openclaw/issues/1909)

2714. [\[Feature\]: security audit --fix: offer to extract hardcoded secrets to .env](https://github.com/openclaw/openclaw/issues/2320)

2715. [\[Feature\]: security audit: warn when API keys appear in auth profile names](https://github.com/openclaw/openclaw/issues/2321)

2716. [\[Feature\]: security audit: add mention pattern context to open groups warning](https://github.com/openclaw/openclaw/issues/2322)

2717. [Launch: SotyBot v0.1.0 MVP - The Open Agent Engine](https://github.com/openclaw/openclaw/pull/7315)

2718. [feat\(provider\) Add Key-less AI Integration via Puter](https://github.com/openclaw/openclaw/pull/7295)

2719. [feat: Auto-configure Z.AI MCP tools during onboard](https://github.com/openclaw/openclaw/issues/18741)

2720. [\[Bug\]: Slack plugin does not propagate mediaLocalRoots — local file uploads fail after v2026.3.2](https://github.com/openclaw/openclaw/issues/36477)

2721. [\[Bug\]: openclaw doctor false-positive for memory embeddings when using qmd](https://github.com/openclaw/openclaw/issues/19943)

2722. [Bug Report: Cascading deployment failures on Linux + NVM + PM2 environment](https://github.com/openclaw/openclaw/issues/26252)

2723. [Bug: Cron completion announce interrupts in-flight user reply \(typing stops, response dropped\)](https://github.com/openclaw/openclaw/issues/24735)

2724. [\[SEC\] Security PR hygiene gate: block binary artifacts and over-broad multi-surface patches](https://github.com/openclaw/openclaw/issues/35936)

2725. [\[SEC\] Enforce minimal, reviewable scope for security PRs and block binary artifacts](https://github.com/openclaw/openclaw/issues/36085)

2726. [\[Bug\]: RangeError in config.get RPC with Multiple Channels](https://github.com/openclaw/openclaw/issues/36508)

2727. [fix\(schema\): preserve sibling properties when resolving $ref](https://github.com/openclaw/openclaw/pull/5447)

2728. [iMessage: FDA does not propagate via LaunchAgent/Login Item; imsg send silently fails on macOS 26](https://github.com/openclaw/openclaw/issues/5116)

2729. [Discord account-to-agent routing falls back to default agent instead of matching by account name](https://github.com/openclaw/openclaw/issues/39428)

2730. [docs\(gateway\): add Windows no-Docker hardening fallback guide](https://github.com/openclaw/openclaw/pull/38932)

2731. [fix\(ui\): preserve Telegram sender attribution in dashboard chat](https://github.com/openclaw/openclaw/pull/39172)

2732. [fix\(chat\): preserve Telegram sender labels in dashboard history](https://github.com/openclaw/openclaw/pull/39414)

2733. [fix\(mattermost\): isolate sessions per channel message using post.id as thread root](https://github.com/openclaw/openclaw/pull/29896)

2734. [feat\(mattermost\): add block streaming edit-in-place support](https://github.com/openclaw/openclaw/pull/25635)

2735. [feat\(mattermost\): enable threaded replies in channels](https://github.com/openclaw/openclaw/pull/19274)

2736. [feat\(mattermost\): add replyToMode threading support](https://github.com/openclaw/openclaw/pull/16570)

2737. [mattermost: honor account requireMention override](https://github.com/openclaw/openclaw/pull/22075)

2738. [fix\(auth\): extract email from OpenAI Codex JWT to prevent profile overwrite \( 24787\)](https://github.com/openclaw/openclaw/pull/24967)

2739. [security: fix critical vulnerabilities identified in audit](https://github.com/openclaw/openclaw/pull/35213)

2740. [feat\(exec\): Support custom shell path for executing commands](https://github.com/openclaw/openclaw/pull/39413)

2741. [fix\(ui\): enable Save when editing agents without existing config entries](https://github.com/openclaw/openclaw/pull/39306)

2742. [fix\(telegram\): re-upload webhook certificate on channel restart](https://github.com/openclaw/openclaw/pull/39371)

2743. [fix\(ui\): support agent config union schemas in config form analyzer](https://github.com/openclaw/openclaw/pull/39397)

2744. [Config: fail closed invalid config loads](https://github.com/openclaw/openclaw/pull/39071)

2745. [fix\(ui\): reset overview model controls when switching agents](https://github.com/openclaw/openclaw/pull/39401)

2746. [Codex/monster prod ready](https://github.com/openclaw/openclaw/pull/39396)

2747. [Pi Runner: gate parallel tool calls to compatible APIs](https://github.com/openclaw/openclaw/pull/39356)

2748. [fix\(ollama\): register custom api for compaction and summarization](https://github.com/openclaw/openclaw/pull/39332)

2749. [fix\(tui\): isolate /new sessions to prevent cross-client broadcast](https://github.com/openclaw/openclaw/pull/39238)

2750. [Gateway: stop and restart unmanaged listeners](https://github.com/openclaw/openclaw/pull/39355)

2751. [fix\(security\): include top-level channels.discord.allowFrom in audit check](https://github.com/openclaw/openclaw/pull/39387)

2752. [Gateway: add safer password-file input for gateway run](https://github.com/openclaw/openclaw/pull/39067)

2753. [fix\(gateway\): forward child session node events to spawnedBy subscribers](https://github.com/openclaw/openclaw/pull/39386)

2754. [chore\(scripts\): pass OPENCLAW INSTALL BROWSER build arg from env](https://github.com/openclaw/openclaw/pull/38993)

2755. [Gateway: add safer password-file input for gateway run \( 39067\)](https://github.com/openclaw/openclaw/commit/4062aa5e5d476283594fb27b01a356be0a152b0b)

2756. [Control UI: 'Unsupported schema node' error in Agent List](https://github.com/openclaw/openclaw/issues/39380)

2757. [fix\(ui\): auto-create agent config entry so agents-page edits mark form dirty](https://github.com/openclaw/openclaw/pull/39326)

2758. [fix\(cache\): stabilize runtimeChannel across turn types for prompt cache efficiency](https://github.com/openclaw/openclaw/pull/25548)

2759. [fix\(telegram\): honor commands.allowFrom in native command auth](https://github.com/openclaw/openclaw/pull/39310)

2760. [fix\(gateway\): distinguish disconnected from stuck in health-monitor restart reason](https://github.com/openclaw/openclaw/pull/36436)

2761. [fix\(update\): infer default channel from git tag/branch](https://github.com/openclaw/openclaw/pull/28040)

2762. [fix\(auto-reply\): strip unscheduled reminder note before delivery](https://github.com/openclaw/openclaw/pull/39330)

2763. [fix\(agents\): filter internal tool-failure reasoning from subagent output](https://github.com/openclaw/openclaw/pull/39367)

2764. [Runner: normalize malformed tool call names before dispatch](https://github.com/openclaw/openclaw/pull/39328)

2765. [Daemon: handle degraded systemd status checks](https://github.com/openclaw/openclaw/pull/39325)

2766. [docs: Creating skills link in menu / process actions](https://github.com/openclaw/openclaw/pull/24046)

2767. [Fix/Complete LINE requireMention gating behavior](https://github.com/openclaw/openclaw/pull/35847)

2768. [Clarify sessions spawn thread-bound guidance and fallbacks](https://github.com/openclaw/openclaw/pull/34542)

2769. [fix\(acp\): avoid inline delivery for oneshot run spawns](https://github.com/openclaw/openclaw/pull/39014)

2770. [fix: inject SSE event field for anthropic-messages proxies](https://github.com/openclaw/openclaw/pull/37734)

2771. [\[Bug\]: Security audit doesn't check top-level channels.discord.allowFrom for slash commands](https://github.com/openclaw/openclaw/issues/39341)

2772. [\[codex\] BlueBubbles: force private API for Tahoe text sends](https://github.com/openclaw/openclaw/pull/39011)

2773. [feat: add Fal OpenRouter provider core wiring](https://github.com/openclaw/openclaw/pull/23942)

2774. [fix\(ollama\): preserve local limits and native thinking fallback](https://github.com/openclaw/openclaw/pull/39292)

2775. [fix\(ollama\): register API provider for compaction and summarization](https://github.com/openclaw/openclaw/pull/38835)

2776. [Telegram: allow named-account DMs through with per-account session key\( 32351\)](https://github.com/openclaw/openclaw/pull/32426)

2777. [Logging: Add configurable log dir](https://github.com/openclaw/openclaw/pull/19867)

2778. [mutual skill](https://github.com/openclaw/openclaw/pull/39311)

2779. [fix\(agents\): always register Ollama provider when explicitly configured](https://github.com/openclaw/openclaw/pull/33726)

2780. [fix\(daemon\): add systemd system service fallback for VPS/cloud servers](https://github.com/openclaw/openclaw/pull/37740)

2781. [feat: add priority preemption — heartbeat lane separation](https://github.com/openclaw/openclaw/pull/18962)

2782. [Daemon: harden WSL2 systemctl install checks](https://github.com/openclaw/openclaw/pull/39294)

2783. [fix\(telegram\): avoid duplicate final sends on unmodified preview edits](https://github.com/openclaw/openclaw/pull/34983)

2784. [fix\(exec\): prioritize user 'always allow' config over tool defaults \(ai-assisted fix\)](https://github.com/openclaw/openclaw/pull/20435)

2785. [feat: per-agent cwd config option for tool working directory](https://github.com/openclaw/openclaw/pull/32845)

2786. [fix\(daemon\): handle generic systemctl is-enabled failures](https://github.com/openclaw/openclaw/pull/36123)

2787. [fix\(telegram\): support negative IDs in groupAllowFrom \( 36753\) \( 37134\)](https://github.com/openclaw/openclaw/commit/a7f6e0a9216c60f2220bc8671e20e77f30be0691)

2788. [fix\(cron\): allow message tool in agentTurn when delivery mode is none](https://github.com/openclaw/openclaw/pull/30339)

2789. [Feature: Skill manifest.json + runtime sandbox for secure skill installation](https://github.com/openclaw/openclaw/issues/28360)

2790. [fix\(docker\): preserve gateway token on docker-setup.sh re-run and align compose env defaults](https://github.com/openclaw/openclaw/pull/33097)

2791. [test\(ui\): reduce gateway client test mocking](https://github.com/openclaw/openclaw/pull/39251)

2792. [fix\(memory\): index and search in FTS-only mode \(provider none\)](https://github.com/openclaw/openclaw/pull/39255)

2793. [Docs: add freeCodeCamp OpenClaw full tutorial to showcase](https://github.com/openclaw/openclaw/pull/9151)

2794. [fix\(agents\): normalize mangled tool names and IDs from OpenAI-compati…](https://github.com/openclaw/openclaw/pull/39245)

2795. [fix\(gateway\): prevent browser rate-limit self-DoS on missing credentials](https://github.com/openclaw/openclaw/pull/38725)

2796. [fix\(config\): preserve configured values on invalid config validation fallback](https://github.com/openclaw/openclaw/pull/19510)

2797. [fix\(memory\): preserve FTS5 BM25 relevance in bm25RankToScore \( 5767\)](https://github.com/openclaw/openclaw/pull/33757)

2798. [docs\(session-tool\): fix subagent spawn policy drift with maxSpawnDepth](https://github.com/openclaw/openclaw/pull/39239)

2799. [fix\(security\): throw on config validation failure instead of returning empty config](https://github.com/openclaw/openclaw/pull/9040)

2800. [refactor: unify account-scoped dm security policy resolver](https://github.com/openclaw/openclaw/commit/b4566499749449c7c25f14fb41530036fcea7338)

2801. [fix\(ui\): separate device token from shared auth token](https://github.com/openclaw/openclaw/pull/37382)

2802. [memory.qmd.searchMode config validation rejects valid mcporter tool names](https://github.com/openclaw/openclaw/issues/27801)

2803. [fix\(gateway\): flush pending chat delta before tool start events](https://github.com/openclaw/openclaw/pull/39234)

2804. [fix\(gateway\): prevent webchat from inheriting external routes on channel-scoped sessions](https://github.com/openclaw/openclaw/pull/39175)

2805. [Docker: fix token mismatch and add dev setup workflow](https://github.com/openclaw/openclaw/pull/9999)

2806. [feat\(telegram\): support local Bot API server via apiRoot config](https://github.com/openclaw/openclaw/pull/18170)

2807. [feat: add Fal OpenRouter onboarding and configure UX](https://github.com/openclaw/openclaw/pull/23944)

2808. [feat: add ZHIPU provider + doctor chat check \(Phase 1A\)](https://github.com/openclaw/openclaw/pull/22941)

2809. [Phase 1B.2: Offline contract fixtures for ZHIPU parsing](https://github.com/openclaw/openclaw/pull/24953)

2810. [feat\(hooks\): add before llm call, after llm call, before response emit tool/content mutating hooks \[claude, human dev...](https://github.com/openclaw/openclaw/pull/33916)

2811. [feat\(hooks\): add before llm call and before response emit modifying hooks \[claude, human developer oversight\]](https://github.com/openclaw/openclaw/pull/37956)

2812. [feat\(hooks\): add before llm call plugin hook for LLM input interception](https://github.com/openclaw/openclaw/pull/39195)

2813. [fix\(systemd,gateway\): resolve orphan subprocesses and port 18789 hangs](https://github.com/openclaw/openclaw/pull/38463)

2814. [fix\(config\): bump gemini alias to 3.1-pro-preview and gpt alias to 5.4](https://github.com/openclaw/openclaw/pull/38638)

2815. [fix\(discord\): honor proxy for REST via carbon dispatcher](https://github.com/openclaw/openclaw/pull/37608)

2816. [this is my first fork](https://github.com/openclaw/openclaw/pull/9257)

2817. [My dev](https://github.com/openclaw/openclaw/pull/38922)

2818. [fix: point misplaced Feishu plugin creds to channels.feishu](https://github.com/openclaw/openclaw/pull/38325)

2819. [docs: clarify NVIDIA refs with slash-containing model ids](https://github.com/openclaw/openclaw/pull/38324)

2820. [Openclaw main](https://github.com/openclaw/openclaw/pull/39177)

2821. [fix\(agents\): warn on unrecognised model ID instead of silently falling back](https://github.com/openclaw/openclaw/pull/38631)

2822. [fix\(podman\): evaluate GATEWAY BIND after sourcing .env](https://github.com/openclaw/openclaw/pull/38785)

2823. [fix\(agents\): preserve Azure streaming usage compat in openai-completions](https://github.com/openclaw/openclaw/pull/38798)

2824. [fix: re-add long dep removed in 22481 \(breaks baileys rc.9 at runtime\)](https://github.com/openclaw/openclaw/pull/38711)

2825. [fix: patch missing long dep in baileys rc.9 via pnpm.packageExtensions](https://github.com/openclaw/openclaw/pull/39171)

2826. [Docker: harden Mac Docker setup, runtime tooling, and migration docs](https://github.com/openclaw/openclaw/pull/32424)

2827. [fix\(ci\): restore strip-ansi and typecheck fixtures](https://github.com/openclaw/openclaw/pull/39146)

2828. [fix\(security\): strip external content markers from assistant output](https://github.com/openclaw/openclaw/pull/24583)

2829. [fix\(pairing\): add brute-force protection for DM pairing codes](https://github.com/openclaw/openclaw/pull/23692)

2830. [fix\(models\): support minimax-portal coding plan vlm routing for image tool](https://github.com/openclaw/openclaw/pull/33953)

2831. [Security: path traversal outside apply patch block workspace](https://github.com/openclaw/openclaw/pull/39161)

2832. [feat\(tui\): add kitty-style interactive theme picker](https://github.com/openclaw/openclaw/pull/38982)

2833. [bug: Spanish \(es\) locale missing from published npm package build artifacts](https://github.com/openclaw/openclaw/issues/39125)

2834. [refactor: share setup account config patch helper](https://github.com/openclaw/openclaw/commit/b0ac284dae4863a6daaad345032cbb27d7a2521f)

2835. [\[Feature\]: Optional session activity watchdog and alerts \(blocked by 39127\)](https://github.com/openclaw/openclaw/issues/39141)

2836. [fix\(voice-call\): add missing fields to plugin config JSON Schema](https://github.com/openclaw/openclaw/pull/38892)

2837. [fix\(pre-commit\): use single pytest dependency specifier](https://github.com/openclaw/openclaw/pull/39137)

2838. [fix\(discord\): report connected state so health-monitor can restart stuck accounts](https://github.com/openclaw/openclaw/pull/20967)

2839. [feat\(memory\): add native Telnyx embedding provider](https://github.com/openclaw/openclaw/pull/18204)

2840. [feat\(config\): add reasoningDefault to agents.defaults](https://github.com/openclaw/openclaw/pull/39115)

2841. [fix\(voice-call\): add staleCallReaperSeconds and webhookSecurity to co…](https://github.com/openclaw/openclaw/pull/39109)

2842. [fix\(discord\): eliminate false '⚠️ Tried to set X but current model is Y' warning in model picker](https://github.com/openclaw/openclaw/pull/39105)

2843. [fix\(daemon\): Windows gateway restart - avoid double restart and EADDRINUSE](https://github.com/openclaw/openclaw/pull/39122)

2844. [reduce image size, offer slim image](https://github.com/openclaw/openclaw/pull/38479)

2845. [fix\(security\): harden install base drift cleanup](https://github.com/openclaw/openclaw/commit/d72734946ab4b68cf205e5f0de9caf875f8621ca)

2846. [Fix stale provider baseUrl overriding explicit config in merge mode](https://github.com/openclaw/openclaw/pull/39103)

2847. [feat: use camel to resist prompt injection](https://github.com/openclaw/openclaw/pull/17027)

2848. [feat\(models\): upgrade pi-mono to 0.56.2 to support gpt-5.4 natively and fix oauth import paths](https://github.com/openclaw/openclaw/pull/37636)

2849. [fix\(daemon\): normalise whitespace in checkTokenDrift to prevent false-positive warning](https://github.com/openclaw/openclaw/pull/39108)

2850. [fix: Prevent plaintext apiKey from env being saved to models.json](https://github.com/openclaw/openclaw/pull/39100)

2851. [fix\(security\): stage installs before publish](https://github.com/openclaw/openclaw/commit/6aa80844b82e9bb991e71e1d4a5ea62655a5bb25)

2852. [fix\(security\): harden fs-safe copy writes](https://github.com/openclaw/openclaw/commit/74ecdec9bab0d5b11ca0b03cfeef41a41c6b96f4)

2853. [ui: refine zh-CN i18n and make weekday labels follow selected locale](https://github.com/openclaw/openclaw/pull/39028)

2854. [fix\(agents\): treat Anthropic 402 as rate limit instead of billing](https://github.com/openclaw/openclaw/pull/38970)

2855. [fix\(gateway\): clear stale Slack socket state after disconnect](https://github.com/openclaw/openclaw/pull/39083)

2856. [feat\(agents\): expose tools and their schemas via new after tools resolved hook \[AI-assisted\]](https://github.com/openclaw/openclaw/pull/18860)

2857. [fix\(cron\): prevent duplicate isolated runs from watchdog timer race](https://github.com/openclaw/openclaw/pull/39054)

2858. [fix: normalize mangled tool names and IDs from OpenAI-compatible](https://github.com/openclaw/openclaw/pull/39091)

2859. [CI: restore main detect-secrets scan](https://github.com/openclaw/openclaw/pull/38438)

2860. [tests: fix detect-secrets false positives](https://github.com/openclaw/openclaw/pull/39084)

2861. [fix\(test\): add missing headers to diffs index test mock](https://github.com/openclaw/openclaw/pull/39041)

2862. [fix\(agents\): prevent limitHistoryTurns from orphaning toolResult messages](https://github.com/openclaw/openclaw/pull/39079)

2863. [fix\(gateway\): accept http:// and https:// loopback URLs in isSecureWebSocketUrl](https://github.com/openclaw/openclaw/pull/38909)

2864. [fix\(tests\): add missing headers to diffs index.test.ts localReq mock](https://github.com/openclaw/openclaw/pull/39047)

2865. [fix\(security\): resolve C-1 memory leak and H-2 origin validation bypass](https://github.com/openclaw/openclaw/pull/34796)

2866. [feat: add dev-mode flag to relax security for dev environments](https://github.com/openclaw/openclaw/pull/37337)

2867. [Security: add configurable unpaired DM responses](https://github.com/openclaw/openclaw/pull/39065)

2868. [feat: Add DuckDuckGo as free web search provider](https://github.com/openclaw/openclaw/pull/18442)

2869. [Fix: Auto-resolve agent's bound accountId in message tool](https://github.com/openclaw/openclaw/pull/26576)

2870. [Security: harden gateway timeouts and auth store sealing](https://github.com/openclaw/openclaw/pull/39059)

2871. [fix\(security\): use icacls /sid for locale-independent Windows ACL audit](https://github.com/openclaw/openclaw/pull/38900)

2872. [Security: unpaired message response leaks platform identity](https://github.com/openclaw/openclaw/issues/29945)

2873. [Use multi-stage docker build to reduce image size from 3.03GB - 2.53GB.](https://github.com/openclaw/openclaw/pull/22491)

2874. [chore: Update Node.js version instructions in openclaw.mjs](https://github.com/openclaw/openclaw/pull/39056)

2875. [fix\(security\): use icacls /sid for locale-independent Windows ACL audit \( 38900\)](https://github.com/openclaw/openclaw/commit/7735a0b85c72a39b4cb88793e5f46e0f73538b87)

2876. [fix\(security\): add Russian Cyrillic SYSTEM locale for Windows ACL audit](https://github.com/openclaw/openclaw/pull/35852)

2877. [fix\(security\): avoid localized NT AUTHORITY ACL false positives on Windows](https://github.com/openclaw/openclaw/pull/35874)

2878. [feat\(agent-files\): add word wrap toggle functionality and related styles](https://github.com/openclaw/openclaw/pull/39060)

2879. [Jules 6342896346466712618 1b976266](https://github.com/openclaw/openclaw/pull/39048)

2880. [onboard: add tools profile picker step and --tools-profile](https://github.com/openclaw/openclaw/pull/36868)

2881. [fix\(security\): strip custom auth headers on cross-origin redirects](https://github.com/openclaw/openclaw/commit/46715371b0612a6f9114dffd1466941ac476cef5)

2882. [fix\(security\): redact resolved secrets from models.json](https://github.com/openclaw/openclaw/pull/37568)

2883. [Agents/media: restore agent-scoped and iMessage attachment roots](https://github.com/openclaw/openclaw/pull/39034)

2884. [AI-assisted: Gateway hook event routing respects target agent session](https://github.com/openclaw/openclaw/pull/39046)

2885. [Channels: omit redundant not-configured status error](https://github.com/openclaw/openclaw/pull/39017)

2886. [fix\(memory\): close stale SQLite connection after qmd update](https://github.com/openclaw/openclaw/pull/16917)

2887. [fix\(ci\): exclude Fastlane private-key sentinels from detect-secrets](https://github.com/openclaw/openclaw/pull/39039)

2888. [Regression \(2026.2.26\): image tool can't read iMessage attachments — mediaLocalRoots doesn't include attachmentRoots](https://github.com/openclaw/openclaw/issues/30170)

2889. [Internal tools should use loopback when gateway bind is 'lan'](https://github.com/openclaw/openclaw/issues/21525)

2890. [Mattermost: add interactive model picker](https://github.com/openclaw/openclaw/pull/38767)

2891. [feat\(onboard\): auto-discover models for custom API providers](https://github.com/openclaw/openclaw/pull/37573)

2892. [Add voice chat and enhance Agent Files](https://github.com/openclaw/openclaw/pull/39019)

2893. [Auto-reply: scope allowlist store writes by account](https://github.com/openclaw/openclaw/pull/39015)

2894. [feat\(gateway\): add gateway.service.launcher config for custom service wrappers](https://github.com/openclaw/openclaw/pull/28525)

2895. [feat: notify user on model failover](https://github.com/openclaw/openclaw/pull/28452)

2896. [TTS: resolve core channel ids without plugin registry](https://github.com/openclaw/openclaw/pull/32214)

2897. [test\(gateway\): guard JSON BlueBubbles webhook passthrough](https://github.com/openclaw/openclaw/pull/32321)

2898. [Agent: sanitize tool schemas across Google providers](https://github.com/openclaw/openclaw/pull/32371)

2899. [fix\(mattermost\): accept interaction actions when label matches id](https://github.com/openclaw/openclaw/pull/38992)

2900. [fix\(providers\): make all models available in kilocode provider](https://github.com/openclaw/openclaw/pull/32352)

2901. [docs: refresh README overview for channels and providers](https://github.com/openclaw/openclaw/pull/38990)

2902. [feat: Implement agent access control for group chats](https://github.com/openclaw/openclaw/pull/30897)

2903. [fix: selective context gating for OWNER ONLY privacy tags \( 11900\)](https://github.com/openclaw/openclaw/pull/21861)

2904. [\[Feature\] Session Initialization Hook System - Enforce Context Loading at Session Start](https://github.com/openclaw/openclaw/issues/38917)

2905. [\[Feature\]:Feature Request: Add exec plugin for terminal command execution](https://github.com/openclaw/openclaw/issues/38704)

2906. [feat\(agents\): add workspaceConfig.allowedExternalPaths for trusted symlinked files](https://github.com/openclaw/openclaw/pull/38576)

2907. [fix\(gateway\): prevent health monitor stale-socket restart loop in multi-account setups](https://github.com/openclaw/openclaw/pull/34113)

2908. [fix\(gateway\): improve headless Linux systemd recovery hints](https://github.com/openclaw/openclaw/pull/38941)

2909. [feat\(tui\): add /theme command with 6 color themes](https://github.com/openclaw/openclaw/pull/26279)

2910. [fix\(config\): migrate plugins.allow when extensions exist \( 19995\)](https://github.com/openclaw/openclaw/pull/27766)

2911. [Update README.md](https://github.com/openclaw/openclaw/pull/38662)

2912. [fix\(models\): skip cancelled token persistence](https://github.com/openclaw/openclaw/pull/38949)

2913. [\[Bug\]: Cron jobs lost during gateway restart \(race condition in persistence\)](https://github.com/openclaw/openclaw/issues/37605)

2914. [Config/Compaction: expose safeguard preserve and quality settings](https://github.com/openclaw/openclaw/pull/25557)

2915. [docs: Add security scan workflow template \(Trivy + KICS + TruffleHog\)](https://github.com/openclaw/openclaw/pull/38664)

2916. [\[Bug\]: Runtime events and reasoning toggle mutate system prompt, invalidating prompt cache on every turn \(all providers\)](https://github.com/openclaw/openclaw/issues/36520)

2917. [fix\(agents\): strip legacy dump blocks from assistant text](https://github.com/openclaw/openclaw/pull/38925)

2918. [\[Bug\]: TTS tagged mode non-functional — system prompt/parser mismatch + cross-block tag splitting](https://github.com/openclaw/openclaw/issues/38937)

2919. [fix: flatten remote markdown images](https://github.com/openclaw/openclaw/pull/38895)

2920. [fix\(agents\): follow symlinks pointing outside workspace boundary for bootstrap files](https://github.com/openclaw/openclaw/pull/38653)

2921. [fix\(signal\): map control events and support new reaction payload shapes](https://github.com/openclaw/openclaw/pull/31347)

2922. [feat\(voice-call\): add Twilio non-US region support \(region/edge config\)](https://github.com/openclaw/openclaw/pull/20058)

2923. [macos: add secure remote gateway token import in settings and onboarding](https://github.com/openclaw/openclaw/pull/25230)

2924. [fix\(skills\): discover workspace skills across full candidate root window](https://github.com/openclaw/openclaw/pull/38915)

2925. [config/memory: allow string providers with plugin slot validation](https://github.com/openclaw/openclaw/pull/38612)

2926. [\[Bug\]: Telegram group mentions to bot fail under privacy mode; commands/replies work, plain @mentions don’t](https://github.com/openclaw/openclaw/issues/28085)

2927. [feat: Telegram- expose streamThrottleMs and minInitialChars config for smoother native draft streaming](https://github.com/openclaw/openclaw/pull/38255)

2928. [fix\(sessions\): include requester identity in a2a prompts](https://github.com/openclaw/openclaw/pull/38579)

2929. [Browser: accept top-level act ref fields](https://github.com/openclaw/openclaw/pull/38790)

2930. [fix: harden normalizeE164 against empty/invalid inputs returning bare '+'](https://github.com/openclaw/openclaw/pull/22335)

2931. [docs\(security\): clarify trusted operator control surfaces](https://github.com/openclaw/openclaw/commit/53a7e3b6e56ac35c5da652ee294564d30dc1d33b)

2932. [fix\(whatsapp\): resolve active listener lookup for non-default account names](https://github.com/openclaw/openclaw/pull/38861)

2933. [security\(browser\): add input validation for evaluate\(\) function](https://github.com/openclaw/openclaw/pull/38845)

2934. [security\(windows\): enhance command argument validation](https://github.com/openclaw/openclaw/pull/38846)

2935. [IRC: fix ghost connections by keeping provider promise pending until …](https://github.com/openclaw/openclaw/pull/30107)

2936. [chore: fix typo in src/config/sessions/store.ts](https://github.com/openclaw/openclaw/pull/32405)

2937. [fix\(webchat\): use agent identity name in session dropdown](https://github.com/openclaw/openclaw/pull/38765)

2938. [fix\(ui\): handle content array in tool result extraction \(Issue 38223\)](https://github.com/openclaw/openclaw/pull/38870)

2939. [fix\(telegram\): resolve session entry for /stop in forum topics](https://github.com/openclaw/openclaw/pull/38733)

2940. [fix\(agents\): clarify unavailable core tool warnings](https://github.com/openclaw/openclaw/pull/38849)

2941. [CI: re-enable dead-code report and add CodeQL security analysis](https://github.com/openclaw/openclaw/pull/37819)

2942. [fix\(feishu\): reject non-Feishu IDs in send target resolution](https://github.com/openclaw/openclaw/pull/34821)

2943. [fix\(whatsapp\): resolve participant for group reactions \(LID + fallback\)](https://github.com/openclaw/openclaw/pull/36303)

2944. [feat: add Azure api-version support for OpenAI‑compatible chat completions](https://github.com/openclaw/openclaw/pull/37717)

2945. [feat\(security\): add command-audit plugin to enforce argument-level guardrails beyond simple allowlists](https://github.com/openclaw/openclaw/pull/23840)

2946. [macOS app: permissions modal content is clipped/cut off](https://github.com/openclaw/openclaw/issues/26917)

2947. [fix: skip detached spawn on Windows to prevent orphaned gateway process](https://github.com/openclaw/openclaw/pull/38692)

2948. [\[Bug\]: P0 Bug Report: Catastrophic and Persistent Vision System Failure in a Specific Agent Instance](https://github.com/openclaw/openclaw/issues/38821)

2949. [feat: configurable heartbeat ack token](https://github.com/openclaw/openclaw/pull/38779)

2950. [Formalize Agent-to-Agent Learning with Policy-Governed Knowledge Transfer](https://github.com/openclaw/openclaw/pull/38764)

2951. [fix\(agents\): preserve supportsUsageInStreaming for Azure OpenAI endpoints](https://github.com/openclaw/openclaw/pull/38793)

2952. [feat\(tui\): inline image rendering via MEDIA: protocol](https://github.com/openclaw/openclaw/pull/36740)

2953. [feat: add protection guard for openclaw.json in agent file tools](https://github.com/openclaw/openclaw/pull/29856)

2954. [fix\(whatsapp\): catch connection-phase errors in reconnect loop \(AI-assisted\)](https://github.com/openclaw/openclaw/pull/26760)

2955. [UI: add Italian locale support to Control UI i18n](https://github.com/openclaw/openclaw/pull/26559)

2956. [Infra/tests: harden tailnet status path and SSRF media mocks](https://github.com/openclaw/openclaw/pull/26787)

2957. [security\(ci\): reduce workflow GITHUB TOKEN permissions](https://github.com/openclaw/openclaw/pull/27748)

2958. [security\(media\): harden MIME sanitization for 9795](https://github.com/openclaw/openclaw/pull/27767)

2959. [Gateway: periodically recover pending outbound deliveries](https://github.com/openclaw/openclaw/pull/32350)

2960. [fix\(whatsapp\): process recent append upserts after reconnect](https://github.com/openclaw/openclaw/pull/32447)

2961. [WhatsApp: normalize Brazilian phone numbers by removing 9th digit \(fixes 20187\)](https://github.com/openclaw/openclaw/pull/25819)

2962. [fix\(ci\): re-enable detect-secrets on main](https://github.com/openclaw/openclaw/pull/38774)

2963. [feat\(feishu\): expose reaction actions for agent message tool](https://github.com/openclaw/openclaw/pull/33991)

2964. [fix\(gateway\): refresh service env after update.run success](https://github.com/openclaw/openclaw/pull/26401)

2965. [Feature: gateway-level auto-escalation from specialist agents to coordinator with synchronous handoff](https://github.com/openclaw/openclaw/issues/38737)

2966. [feat\(spawn\): per-spawn tool permissions for sessions spawn](https://github.com/openclaw/openclaw/pull/23506)

2967. [feat\(core\): split A runtime hooks, node policy, slug routing, and image pre-analysis](https://github.com/openclaw/openclaw/pull/38739)

2968. [fix\(gateway\): add drain delay between health-monitor stop and start](https://github.com/openclaw/openclaw/pull/38227)

2969. [docs: fix stale PR WORKFLOW.md reference in AGENTS.md](https://github.com/openclaw/openclaw/pull/38724)

2970. [fix\(gateway\): auto-approve all device pairing for localhost connections](https://github.com/openclaw/openclaw/pull/22712)

2971. [Fix Antigravity server side checks and returning Version error](https://github.com/openclaw/openclaw/pull/5210)

2972. [fix\(gateway\): prevent browser rate-limit death spiral on missing credentials](https://github.com/openclaw/openclaw/pull/36138)

2973. [fix: allow Onboard UI to overwrite existing provider apiKey/baseUrl](https://github.com/openclaw/openclaw/pull/38674)

2974. [fix\(security\): fail-closed SSRF protection for node camera downloads](https://github.com/openclaw/openclaw/pull/26225)

2975. [Gateway: emit pet activity status](https://github.com/openclaw/openclaw/pull/38678)

2976. [fix\(web-search\): add openrouter provider; auto-detect sk-or- perplexity key as openrouter](https://github.com/openclaw/openclaw/pull/38034)

2977. [fix- Auto-reply: improve user-facing error messages](https://github.com/openclaw/openclaw/pull/21141)

2978. [fix\(gateway\): stop stale-socket restarts before first event](https://github.com/openclaw/openclaw/pull/38643)

2979. [Address the thinking block failures when using Github Copilot model](https://github.com/openclaw/openclaw/pull/38616)

2980. [fix\(gateway\): summarize provider error JSON instead of forwarding raw payload](https://github.com/openclaw/openclaw/pull/38655)

2981. [fix\(gateway\): stop stale-socket restarts before first event \( 38643\)](https://github.com/openclaw/openclaw/commit/8873e13f1e6f86afd5a2781d2257cc2efc2c11b2)

2982. [docs: added tech stack to the README](https://github.com/openclaw/openclaw/pull/38400)

2983. [Add Spanish language support and finalize locale integration](https://github.com/openclaw/openclaw/pull/35075)

2984. [fix: sessions.list reflects selected model immediately \(incl. default\)](https://github.com/openclaw/openclaw/pull/27735)

2985. [Fix local MEDIA paths in assistant replies](https://github.com/openclaw/openclaw/pull/38572)

2986. [fix\(agents\): preserve code fences in subagent announce prompts](https://github.com/openclaw/openclaw/pull/25148)

2987. [fix\(terminal\): redirect note output to stderr in JSON/RPC mode](https://github.com/openclaw/openclaw/pull/25152)

2988. [fix\(abort\): add Korean stop phrases and cancel/quit triggers](https://github.com/openclaw/openclaw/pull/26143)

2989. [fix\(slack\): default includeReadThreadId to true in handleSlackMessageAction](https://github.com/openclaw/openclaw/pull/25143)

2990. [fix\(memory\): correct off-by-one in memory flush cycle dedup](https://github.com/openclaw/openclaw/pull/26145)

2991. [fix: deduplicate snapshot field reads and add test coverage](https://github.com/openclaw/openclaw/pull/38620)

2992. [fix\(msteams\): fix graph fallback trigger and hosted content fetch for DM images](https://github.com/openclaw/openclaw/pull/25142)

2993. [fix\(tts\): use Opus output format for WhatsApp voice notes](https://github.com/openclaw/openclaw/pull/25150)

2994. [Telegram: add pinned-message reads for agents](https://github.com/openclaw/openclaw/pull/38613)

2995. [Feature Request: Video Input Support for Multimodal Models \(e.g., Qwen3.5-VL\)](https://github.com/openclaw/openclaw/issues/38623)

2996. [refactor\(memory\): converge memory plugins to single recommended default path](https://github.com/openclaw/openclaw/pull/38605)

2997. [fix\(failover\): add status 500 and 529 to resolveFailoverReasonFromError](https://github.com/openclaw/openclaw/pull/25138)

2998. [fix\(gateway\): reduce agent timeout and add stuck session auto-recovery](https://github.com/openclaw/openclaw/pull/38303)

2999. [docs: document direct Chrome CDP setup](https://github.com/openclaw/openclaw/pull/38524)

3000. [\[Security\] Sandbox containers have no default pidsLimit - vulnerable to fork bomb attacks](https://github.com/openclaw/openclaw/issues/38604)

去重说明：本页按「标题 + URL」去重后展示。
