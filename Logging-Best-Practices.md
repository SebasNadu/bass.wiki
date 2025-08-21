<h2 data-start="263" data-end="306">🧭 Logging Best Practices (for BASS App)</h2>
<hr data-start="308" data-end="311">
<h3 data-start="313" data-end="337">✅ General Guidelines</h3>
<ul data-start="339" data-end="1241">
<li data-start="339" data-end="546">
<p data-start="341" data-end="373"><strong data-start="341" data-end="373">Avoid <code data-start="349" data-end="371">System.out.println()</code></strong></p>
<ul data-start="376" data-end="546">
<li data-start="376" data-end="455">
<p data-start="378" data-end="455">Use structured logging via SLF4J (<code data-start="412" data-end="425">log.debug()</code>, <code data-start="427" data-end="439">log.info()</code>, etc.) instead.</p>
</li>
<li data-start="458" data-end="546">
<p data-start="460" data-end="546">Structured logs can be redirected, filtered, and managed by tools like ELK or Datadog.</p>
</li>
</ul>
</li>
<li data-start="548" data-end="822">
<p data-start="550" data-end="584"><strong data-start="550" data-end="584">Use clear, meaningful messages</strong></p>
<ul data-start="587" data-end="734">
<li data-start="587" data-end="634">
<p data-start="589" data-end="634">Provide enough context without being verbose.</p>
</li>
<li data-start="637" data-end="734">
<p data-start="639" data-end="734">Use placeholders (<code data-start="657" data-end="661">{}</code>) for variable values to reduce object creation when logging is disabled.</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="738" data-end="822"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span>log.info(</span><span><span class="hljs-string">"User with ID {} logged in from IP {}"</span></span><span>, userId, ipAddress);
</span></span></code></div></div></pre>
</li>
<li data-start="824" data-end="1071">
<p data-start="826" data-end="854"><strong data-start="826" data-end="854">Don’t log sensitive data</strong></p>
<ul data-start="857" data-end="988">
<li data-start="857" data-end="915">
<p data-start="859" data-end="915">Avoid logging passwords, tokens, or credit card numbers.</p>
</li>
<li data-start="918" data-end="985">
<p data-start="920" data-end="985">Example: Instead of logging full JWT or credentials, redact them:</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="991" data-end="1071"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span>log.debug(</span><span><span class="hljs-string">"Received login request with username: {}"</span></span><span>, username);
</span></span></code></div></div></pre>
</li>
<li data-start="1073" data-end="1241">
<p data-start="1075" data-end="1116"><strong data-start="1075" data-end="1116">Use consistent logging across the app</strong></p>
<ul data-start="1119" data-end="1241">
<li data-start="1119" data-end="1170">
<p data-start="1121" data-end="1170">Use the same pattern across services and modules.</p>
</li>
<li data-start="1173" data-end="1241">
<p data-start="1175" data-end="1241">Avoid mixing logging styles (<code data-start="1204" data-end="1219">LoggerFactory</code>, <code data-start="1221" data-end="1233">System.out</code>, etc.).</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1243" data-end="1246">
<h3 data-start="1248" data-end="1281">🔍 Log Levels and When to Use</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Level | Usage Context | Profile Scope | Examples
-- | -- | -- | --
TRACE | Extremely detailed, low-level debugging (typically avoided in most apps) | Rarely used, maybe during local dev or testing | HTTP headers, payload tracing
DEBUG | Diagnostic information useful during development | Enabled in dev profile only | Service flow steps, internal state, SQL statements
INFO | Key application events | Enabled in prod, dev, and test | App started, user logged in, config loaded
WARN | Something unexpected but not causing failure | Enabled in all profiles | Deprecated API used, retry attempts
ERROR | Errors or exceptions that affect flow | Enabled in all profiles | DB failure, service crash, caught exception

</div></div>
<hr data-start="4240" data-end="4243">
<h3 data-start="4245" data-end="4268">🧼 Maintenance Tips</h3>
<ul data-start="4270" data-end="4602">
<li data-start="4270" data-end="4334">
<p data-start="4272" data-end="4334"><strong data-start="4272" data-end="4291">Keep logs clean</strong> — too much <code data-start="4303" data-end="4310">DEBUG</code> can overwhelm dev logs.</p>
</li>
<li data-start="4335" data-end="4424">
<p data-start="4337" data-end="4424"><strong data-start="4337" data-end="4365">Rotate and compress logs</strong> — already handled by your <code data-start="4392" data-end="4423">SizeAndTimeBasedRollingPolicy</code>.</p>
</li>
<li data-start="4425" data-end="4513">
<p data-start="4427" data-end="4513"><strong data-start="4427" data-end="4451">Monitor logs in prod</strong> — tail <code data-start="4459" data-end="4473">logs/app.log</code> or ship to centralized logging service.</p>
</li>
<li data-start="4514" data-end="4602">
<p data-start="4516" data-end="4602"><strong data-start="4516" data-end="4549">Log at source, not downstream</strong> — log where the event happens (controller, service).</p>
</li>
</ul>
<hr data-start="4604" data-end="4607">
<h3 data-start="4609" data-end="4640">🚫 Common Mistakes to Avoid</h3>
<ul data-start="4642" data-end="4859">
<li data-start="4642" data-end="4683">
<p data-start="4644" data-end="4683">❌ Logging entire stack traces at <code data-start="4677" data-end="4683">INFO</code></p>
</li>
<li data-start="4684" data-end="4731">
<p data-start="4686" data-end="4731">❌ Logging full payloads of sensitive requests</p>
</li>
<li data-start="4732" data-end="4814">
<p data-start="4734" data-end="4814">❌ Duplicating the same error log in multiple layers (e.g., controller + service)</p>
</li>
<li data-start="4815" data-end="4859">
<p data-start="4817" data-end="4859">❌ Using different formats per class/module</p>
</li>
</ul>
