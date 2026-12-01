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
