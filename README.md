# -jarvis-x-apk
My Personal AI Assistant
package com.example.jarvis;

import android.app.Activity;
import android.os.Bundle;
import android.widget.*;
import org.json.JSONObject;
import java.net.*;
import java.util.Scanner;

public class MainActivity extends Activity {
    @Override
    protected void onCreate(Bundle b) {
        super.onCreate(b);
        LinearLayout box = new LinearLayout(this);
        box.setOrientation(LinearLayout.VERTICAL);
        box.setPadding(40, 80, 40, 40);
        EditText input = new EditText(this);
        input.setHint("Topic likho");
        Button button = new Button(this);
        button.setText("Search");
        TextView output = new TextView(this);
        ScrollView scroll = new ScrollView(this);
        scrol
package com.example.jarvis;

import android.app.Activity;
import android.os.Bundle;
import android.speech.tts.TextToSpeech;
import android.widget.*;
import org.json.JSONObject;
import java.net.*;
import java.util.Locale;
import java.util.Scanner;

public class MainActivity extends Activity {
    private TextToSpeech tts;
    private TextView output;

    @Override
    protected void onCreate(Bundle b) {
        super.onCreate(b);
        tts = new TextToSpeech(this, status -> {
            if (status == TextToSpeech.SUCCESS) {
                tts.setLanguage(Locale.US);
                tts.setPitch(1.15f);
                tts.setSpeechRate(0.95f);
            }
        });

        LinearLayout box = new LinearLayout(this);
        box.setOrientation(LinearLayout.VERTICAL);
        box.setPadding(40, 80, 40, 40);
        EditText input = new EditText(this);
        input.setHint("Topic likho");
        Button button = new Button(this);
        button.setText("Search");
        output = new TextView(this);
        output.setTextSize(18);
        ScrollView scroll = new ScrollView(this);
        scroll.addView(output);
        box.addView(input);
        box.addView(button);
        box.addView(scroll);
        setContentView(box);

        button.setOnClickListener(v -> {
            String q = input.getText().toString().trim();
            if (q.isEmpty()) return;
            String key = q.toLowerCase();
            String saved = getPreferences(MODE_PRIVATE).getString(key, null);
            if (saved != null) {
                jawab(saved);
                return;
            }
            output.setText("Dhoondh rahi hoon...");
            new Thread(() -> search(q, key)).start();
        });
    }

    private void search(String q, String key) {
        String result;
        try {
            URL url = new URL("https://en.wikipedia.org/w/api.php"
                + "?action=query&format=json&generator=search"
                + "&gsrlimit=1&prop=extracts&exintro=1&explaintext=1"
                + "&gsrsearch=" + URLEncoder.encode(q, "UTF-8"));
            HttpURLConnection c = (HttpURLConnection) url.openConnection();
            c.setRequestProperty("User-Agent", "JarvisX/1.0");
            c.setConnectTimeout(10000);
            c.setReadTimeout(10000);
            String json;
            try (Scanner s = new Scanner(c.getInputStream(), "UTF-8")) {
                json = s.useDelimiter("\\A").next();
            }
            JSONObject pages = new JSONObject(json)
                .getJSONObject("query").getJSONObject("pages");
            result = pages.getJSONObject(pages.keys().next())
                .getString("extract");
            getPreferences(MODE_PRIVATE).edit()
                .putString(key, result).apply();
        } catch (Exception e) {
            result = "Sorry, jawab nahi mila. " + e.getMessage();
        }
        String text = result;
        runOnUiThread(() -> jawab(text));
    }

    private void jawab(String text) {
        output.setText(text);
        String t = text.length() > 500 ? text.substring(0, 500) : text;
        tts.speak(t, TextToSpeech.QUEUE_FLUSH, null, "jarvis");
    }

    @Override
    protected void onDestroy() {
        tts.shutdown();
        super.onDestroy();
    }<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <queries>
        <intent>
            <action android:name="android.intent.action.TTS_SERVICE" />
        </intent>
    </queries>

    <application android:label="JARVIS X">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
}<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <queries>
        <intent>
            <action android:name="android.intent.action.TTS_SERVICE" />
        </intent>
    </queries>

    <application android:label="JARVIS X">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
