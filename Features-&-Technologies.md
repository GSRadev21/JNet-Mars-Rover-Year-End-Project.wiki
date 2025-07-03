<html>
<body>
<!--StartFragment--><html><head></head><body><h1>⚙️ Features &amp; Technologies</h1>
<p>This document outlines all core functionalities and the technologies used to implement them.</p>
<hr>
<h2>🚀 Key Features</h2>
<h3>🔍 Camera Live Feed</h3>
<ul>
<li>
<p>Provides a visual stream of the rover’s surroundings</p>
</li>
<li>
<p>Used for remote monitoring and navigation support</p>
</li>
</ul>
<h3>🌡 Environmental Monitoring</h3>
<ul>
<li>
<p><strong>DHT11 Sensor</strong> captures:</p>
<ul>
<li>
<p>Temperature (°C)</p>
</li>
<li>
<p>Humidity (%)</p>
</li>
</ul>
</li>
<li>
<p>Data is displayed in the GUI</p>
</li>
</ul>
<h3>📏 Obstacle Detection &amp; Autopilot</h3>
<ul>
<li>
<p><strong>Ultrasonic Sensor (HC-SR04)</strong> measures distance to objects</p>
</li>
<li>
<p>If an object is too close, the rover automatically changes direction</p>
</li>
</ul>
<h3>🎮 Manual Movement Control</h3>
<ul>
<li>
<p>User controls rover movement via writing a commands in the ArduinoIDE's console:</p>
<ul>
<li>
<p>F (Forward), B (Backward), L (Left), R (Right), S (Stop)</p>
</li>
</ul>
</li>
<li>
<p>Motor control via L298N driver</p>
</li>
</ul>
<h3>🤖 Robotic Arm Control</h3>
<ul>
<li>
<p>Remote access through the Java GUI</p>
</li>
<li>
<p>Controlled using REST GET API requests:</p>
<ul>
<li>
<p>Rotate base</p>
</li>
<li>
<p>Open/close grip</p>
</li>
<li>
<p>Lift/lower</p>
</li>
<li>
<p>Deploy arm</p>
</li>
</ul>
</li>
<li>
<p>Movements are precisely controlled using servo angles</p>
</li>
</ul>
<h3>🔐 Secure Access &amp; Authentication</h3>
<ul>
<li>
<p>Controlled access to the arm feature</p>
</li>
<li>
<p>Login is required (validated via Azure SQL database)</p>
</li>
<li>
<p>Only verified team members can access arm functionality</p>
</li>
</ul>
<hr>
<h2>🧰 Technology Stack</h2>

Layer | Tools / Languages
-- | --
Microcontroller | ESP32, Arduino C++
Sensors | DHT11, HC-SR04, 4x Servo, Camera
Motor Driver | L298N Dual H-Bridge
Backend | Java 17, Spring Boot, REST API
GUI | Java Swing (AWT-based graphical interface)
Authentication | Azure SQL (JDBC for validation)
Networking | HTTP (wired or Wi-Fi based on ESP32)


<hr>
<p>This combination of technologies creates a reliable, modular, and secure rover control system suited for real-time experiments and practical prototyping.</p></body></html><!--EndFragment-->
</body>
</html>