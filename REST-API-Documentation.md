<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📡 REST API Documentation</h1>
<p>This section describes the available REST endpoints for controlling the Mars Rover Arm's system.</p>
<hr>
<h2>🌐 Base URL</h2>
<pre><code class="language-http">http://&lt;YOUR-PC-IP&gt;:8080/api
</code></pre>
<blockquote>
<p>Replace <code inline="">&lt;YOUR-PC-IP&gt;</code> with the actual IP address of the backend server.</p>
</blockquote>
<hr>
<h2>📦 Endpoints</h2>
<h3>🚗 Arm Movement Control</h3>

Method | Endpoint | Description
-- | -- | --
GET | /lift/angle | Lifts the arm
GET | /deploy/angle | Deploys the arm
GET | /rotate/angle | Rotates the arm
GET | /grip/angle | Opens/closes the arm


<hr>
<h2>🧪 Example</h2>
<pre><code class="language-bash">curl http://192.168.0.103:8080/api/grip/20
</code></pre>
<p>This request will close the rover's arm via the backend server connected to the ESP32.</p></body></html><!--EndFragment-->
</body>
</html>