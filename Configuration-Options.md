<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuration Options</h1>
<p>Eye Relax Reminder offers various customization options to fit your workflow and preferences. This page covers all available settings and how to modify them.</p>
<h2>📁 Configuration File Location</h2>
<p>The app creates a <code>config.json</code> file after the first run:</p>
<p><strong>Windows:</strong> <code>%APPDATA%\EyeRelaxReminder\config.json</code>
<strong>macOS:</strong> <code>~/Library/Application Support/EyeRelaxReminder/config.json</code>
<strong>Linux:</strong> <code>~/.config/EyeRelaxReminder/config.json</code></p>
<h2>⚙️ Basic Settings</h2>
<h3>Default Configuration</h3>
<pre><code class="language-json">{
  "reminderInterval": 20,
  "breakDuration": 20,
  "enableSound": true,
  "startMinimized": false,
  "autostart": true,
  "theme": "system",
  "language": "en"
}
</code></pre>
<h3>Settings Explanation</h3>

Setting | Type | Default | Description
-- | -- | -- | --
reminderInterval | Number | 20 | Minutes between reminders (5-120)
breakDuration | Number | 20 | Seconds to display reminder (10-300)
enableSound | Boolean | true | Play notification sound
startMinimized | Boolean | false | Start hidden in system tray
autostart | Boolean | true | Launch app on system startup
theme | String | "system" | UI theme (light/dark/system)
language | String | "en" | Interface language


<h2>🔧 Advanced Settings</h2>
<h3>Sound Configuration</h3>
<pre><code class="language-json">{
  "sound": {
    "enabled": true,
    "volume": 0.7,
    "customSoundPath": "",
    "soundType": "gentle"
  }
}
</code></pre>
<p><strong>Sound Options:</strong></p>
<ul>
<li><code>volume</code>: 0.0 to 1.0 (0% to 100%)</li>
<li><code>soundType</code>: "gentle", "chime", "bell", "nature"</li>
<li><code>customSoundPath</code>: Path to your own sound file (.mp3, .wav, .ogg)</li>
</ul>
<h3>Display Settings</h3>
<pre><code class="language-json">{
  "display": {
    "opacity": 0.95,
    "position": "center",
    "showOnAllScreens": false,
    "fadeInDuration": 500,
    "fadeOutDuration": 1000
  }
}
</code></pre>
<p><strong>Display Options:</strong></p>
<ul>
<li><code>opacity</code>: 0.1 to 1.0 (10% to 100% transparency)</li>
<li><code>position</code>: "center", "top-left", "top-right", "bottom-left", "bottom-right"</li>
<li><code>showOnAllScreens</code>: Show reminder on all monitors (multi-monitor setup)</li>
<li><code>fadeInDuration</code>: Animation speed in milliseconds</li>
<li><code>fadeOutDuration</code>: Animation speed in milliseconds</li>
</ul>
<h3>Schedule Settings</h3>
<pre><code class="language-json">{
  "schedule": {
    "workingHours": {
      "enabled": false,
      "start": "09:00",
      "end": "17:00"
    },
    "workingDays": {
      "enabled": false,
      "days": [1, 2, 3, 4, 5]
    },
    "breakTime": {
      "enabled": false,
      "start": "12:00",
      "duration": 60
    }
  }
}
</code></pre>
<p><strong>Schedule Options:</strong></p>
<ul>
<li><code>workingHours</code>: Only show reminders during specified hours</li>
<li><code>workingDays</code>: Days of week (0=Sunday, 1=Monday, etc.)</li>
<li><code>breakTime</code>: Pause reminders during lunch break</li>
</ul>
<h2>🎨 Appearance Customization</h2>
<h3>Theme Settings</h3>
<pre><code class="language-json">{
  "appearance": {
    "theme": "system",
    "accentColor": "#007ACC",
    "backgroundColor": "#FFFFFF",
    "textColor": "#000000",
    "borderRadius": 8,
    "fontSize": 16
  }
}
</code></pre>
<p><strong>Theme Options:</strong></p>
<ul>
<li><code>theme</code>: "light", "dark", "system", "auto" (follows system time)</li>
<li><code>accentColor</code>: Hex color for buttons and highlights</li>
<li><code>backgroundColor</code>: Main background color</li>
<li><code>textColor</code>: Text color</li>
<li><code>borderRadius</code>: Corner roundness (0-20 pixels)</li>
<li><code>fontSize</code>: Text size (12-24 pixels)</li>
</ul>
<h3>Custom CSS</h3>
<p>For advanced users, you can inject custom CSS:</p>
<pre><code class="language-json">{
  "customCSS": {
    "enabled": false,
    "cssPath": "/path/to/custom.css"
  }
}
</code></pre>
<h2>🔔 Notification Settings</h2>
<h3>System Integration</h3>
<pre><code class="language-json">{
  "notifications": {
    "useSystemNotifications": false,
    "showPreReminder": true,
    "preReminderTime": 60,
    "focusModeDetection": true,
    "skipWhenFullscreen": true
  }
}
</code></pre>
<p><strong>Notification Options:</strong></p>
<ul>
<li><code>useSystemNotifications</code>: Use OS notifications instead of popup</li>
<li><code>showPreReminder</code>: Show a subtle warning before main reminder</li>
<li><code>preReminderTime</code>: Seconds before main reminder (30-300)</li>
<li><code>focusModeDetection</code>: Skip reminders during presentations</li>
<li><code>skipWhenFullscreen</code>: Skip when fullscreen apps are active</li>
</ul>
<h2>💻 System Integration</h2>
<h3>Startup and Performance</h3>
<pre><code class="language-json">{
  "system": {
    "autostart": true,
    "minimizeToTray": true,
    "closeToTray": true,
    "singleInstance": true,
    "hardwareAcceleration": true,
    "cpuThrottling": true
  }
}
</code></pre>
<p><strong>System Options:</strong></p>
<ul>
<li><code>autostart</code>: Launch on system boot</li>
<li><code>minimizeToTray</code>: Hide to tray instead of taskbar</li>
<li><code>closeToTray</code>: Clicking X minimizes to tray</li>
<li><code>singleInstance</code>: Prevent multiple app instances</li>
<li><code>hardwareAcceleration</code>: Use GPU for animations</li>
<li><code>cpuThrottling</code>: Reduce CPU usage when idle</li>
</ul>
<h2>📊 Statistics and Logging</h2>
<h3>Data Collection</h3>
<pre><code class="language-json">{
  "statistics": {
    "enabled": true,
    "trackBreaksTaken": true,
    "trackBreaksSkipped": true,
    "exportPath": "",
    "retentionDays": 30
  }
}
</code></pre>
<p><strong>Statistics Options:</strong></p>
<ul>
<li><code>enabled</code>: Track usage statistics</li>
<li><code>trackBreaksTaken</code>: Count completed breaks</li>
<li><code>trackBreaksSkipped</code>: Count dismissed reminders</li>
<li><code>exportPath</code>: Auto-export data location</li>
<li><code>retentionDays</code>: How long to keep data (7-365 days)</li>
</ul>
<h2>🔒 Privacy Settings</h2>
<pre><code class="language-json">{
  "privacy": {
    "telemetry": false,
    "crashReports": true,
    "updateChecks": true,
    "analytics": false
  }
}
</code></pre>
<p><strong>Privacy Options:</strong></p>
<ul>
<li><code>telemetry</code>: Send anonymous usage data</li>
<li><code>crashReports</code>: Send crash reports for debugging</li>
<li><code>updateChecks</code>: Check for app updates</li>
<li><code>analytics</code>: Track feature usage (anonymous)</li>
</ul>
<h2>🎯 Profiles and Presets</h2>
<h3>Creating Profiles</h3>
<p>You can create multiple configuration profiles:</p>
<pre><code class="language-json">{
  "profiles": {
    "current": "work",
    "work": {
      "reminderInterval": 20,
      "breakDuration": 20,
      "workingHours": {"enabled": true, "start": "09:00", "end": "17:00"}
    },
    "gaming": {
      "reminderInterval": 30,
      "breakDuration": 15,
      "skipWhenFullscreen": true
    },
    "relaxed": {
      "reminderInterval": 45,
      "breakDuration": 30,
      "soundType": "nature"
    }
  }
}
</code></pre>
<h3>Switching Profiles</h3>
<p><strong>Via System Tray:</strong></p>
<ul>
<li>Right-click tray icon → Profiles → Select profile</li>
</ul>
<p><strong>Via Configuration:</strong></p>
<ul>
<li>Change <code>profiles.current</code> to the desired profile name</li>
</ul>
<h2>📝 Configuration Examples</h2>
<h3>Minimal Distraction Setup</h3>
<pre><code class="language-json">{
  "reminderInterval": 25,
  "breakDuration": 15,
  "enableSound": false,
  "display": {
    "opacity": 0.8,
    "position": "bottom-right",
    "fadeInDuration": 200
  },
  "notifications": {
    "skipWhenFullscreen": true
  }
}
</code></pre>
<h3>Power User Setup</h3>
<pre><code class="language-json">{
  "reminderInterval": 20,
  "breakDuration": 30,
  "schedule": {
    "workingHours": {"enabled": true, "start": "08:00", "end": "18:00"},
    "breakTime": {"enabled": true, "start": "12:00", "duration": 60}
  },
  "sound": {
    "customSoundPath": "/path/to/meditation-bell.mp3",
    "volume": 0.5
  },
  "statistics": {
    "enabled": true,
    "exportPath": "/path/to/eye-break-data"
  }
}
</code></pre>
<h2>🔄 Applying Changes</h2>
<h3>Method 1: Restart App</h3>
<ol>
<li>Quit the app (right-click tray icon → Quit)</li>
<li>Edit <code>config.json</code></li>
<li>Restart the app</li>
</ol>
<h3>Method 2: Hot Reload (if supported)</h3>
<ol>
<li>Edit <code>config.json</code></li>
<li>Right-click tray icon → Reload Configuration</li>
</ol>
<h3>Method 3: Settings UI</h3>
<ul>
<li>Some settings can be changed through the app's settings window</li>
<li>Access via tray icon → Settings</li>
</ul>
<h2>⚠️ Important Notes</h2>
<ul>
<li><strong>Backup your config</strong>: Always backup <code>config.json</code> before major changes</li>
<li><strong>Valid JSON</strong>: Ensure your JSON is properly formatted (use a JSON validator)</li>
<li><strong>Range limits</strong>: Some values have minimum/maximum limits</li>
<li><strong>Restart required</strong>: Most changes require an app restart</li>
<li><strong>Profile conflicts</strong>: Profile settings override global settings</li>
</ul>
<h2>🔍 Troubleshooting Configuration</h2>
<h3>Common Issues</h3>
<p><strong>Config file not found:</strong></p>
<ul>
<li>Run the app once to create the default config file</li>
</ul>
<p><strong>Invalid JSON format:</strong></p>
<ul>
<li>Use a JSON validator to check your syntax</li>
<li>Remove any trailing commas</li>
<li>Ensure all strings are in quotes</li>
</ul>
<p><strong>Settings not applying:</strong></p>
<ul>
<li>Restart the app completely</li>
<li>Check file permissions on the config directory</li>
<li>Verify the setting name and value type</li>
</ul>
<p><strong>Reset to defaults:</strong></p>
<pre><code class="language-bash"># Delete the config file to reset all settings
# Windows:
del "%APPDATA%\EyeRelaxReminder\config.json"

# macOS:
rm "~/Library/Application Support/EyeRelaxReminder/config.json"

# Linux:
rm "~/.config/EyeRelaxReminder/config.json"
</code></pre>
<p>For more help, see the <a href="https://claude.ai/chat/FAQ">FAQ</a> or <a href="https://claude.ai/chat/Common-Issues">Common Issues</a> pages.</p></body></html><!--EndFragment-->
</body>
</html>