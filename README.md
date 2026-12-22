# .github-workflows-build.yml
name: Build King Browser
on:
  push:
  workflow_dispatch:
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Create project
        run: |
          mkdir -p app/src/main/java/com/king/browser
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          EOF
          cat > app/build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.5.2' }
          android {
              namespace 'com.king.browser'
              compileSdk 34
              defaultConfig {
                  applicationId 'com.king.browser'
                  minSdk 24
                  targetSdk 34
                  versionCode 1
                  versionName '1.0'
              }
              compileOptions {
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET"/>
              <application android:label="King Browser"
                  android:theme="@android:style/Theme.DeviceDefault.NoActionBar">
                  <activity android:name=".MainActivity" android:exported="true"
                      android:configChanges="orientation|screenSize|keyboardHidden">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF
          cat > app/src/main/java/com/king/browser/MainActivity.java <<'EOF'
          package com.king.browser;

          import android.app.Activity;
          import android.app.AlertDialog;
          import android.graphics.Bitmap;
          import android.net.Uri;
          import android.os.Bundle;
          import android.view.inputmethod.EditorInfo;
          import android.webkit.*;
          import android.widget.*;
          import java.io.ByteArrayInputStream;
          import org.json.JSONTokener;

          public class MainActivity extends Activity {
              private static final String HOME = "https://duckduckgo.com";
              private static final String[] ADS = {"doubleclick.net", "googlesyndication.com",
                  "googleadservices.com", "adnxs.com", "taboola.com", "outbrain.com"};
              private WebView web;
              private EditText address;
              private String code = "<h1>King Browser</h1>\n<script>\n</script>";

              @Override
              protected void onCreate(Bundle state) {
                  super.onCreate(state);
                  LinearLayout root = new LinearLayout(this);
                  root.setOrientation(LinearLayout.VERTICAL);
                  root.setFitsSystemWindows(true);

                  address = new EditText(this);
                  address.setSingleLine(true);
                  address.setHint("Search or URL");
                  address.setImeOptions(EditorInfo.IME_ACTION_GO);
                  address.setOnEditorActionListener((v, id, e) -> {
                      open(address.getText().toString().trim());
                      return true;
                  });

                  web = new WebView(this);
                  web.getSettings().setJavaScriptEnabled(true);
                  web.getSettings().setDomStorageEnabled(true);
                  web.setWebViewClient(new WebViewClient() {
                      @Override
                      public void onPageStarted(WebView v, String url, Bitmap icon) {
                          address.setText(url);
                      }
                      @Override
                      public boolean shouldOverrideUrlLoading(WebView v, WebResourceRequest r) {
                          String s = r.getUrl().getScheme();
                          return !("http".equals(s) || "https".equals(s));
                      }
                      @Override
                      public WebResourceResponse shouldInterceptRequest(WebView v, WebResourceRequest r) {
                          String host = r.getUrl().getHost();
                          if (host != null && !r.isForMainFrame()) {
                              for (String ad : ADS) {
                                  if (host.equals(ad) || host.endsWith("." + ad)) {
                                      return new WebResourceResponse("text/plain", "utf-8",
                                          new ByteArrayInputStream(new byte[0]));
                                  }
                              }
                          }
                          return null;
                      }
                  });

                  LinearLayout bar = new LinearLayout(this);
                  button(bar, "◀", () -> { if (web.canGoBack()) web.goBack(); });
                  button(bar, "▶", () -> { if (web.canGoForward()) web.goForward(); });
                  button(bar, "⟳", () -> web.reload());
                  button(bar, "⌂", () -> web.loadUrl(HOME));
                  button(bar, "AI", () -> web.loadUrl("https://claude.ai"));
                  button(bar, "Code", this::editor);
                  button(bar, "Src", this::source);

                  root.addView(address);
                  root.addView(web, new LinearLayout.LayoutParams(-1, 0, 1));
                  root.addView(bar);
                  setContentView(root);
                  web.loadUrl(HOME);
              }

              private void button(LinearLayout bar, String text, Runnable action) {
                  Button b = new Button(this);
                  b.setText(text);
                  b.setAllCaps(false);
                  b.setMinWidth(0);
                  b.setMinimumWidth(0);
                  b.setPadding(0, 0, 0, 0);
                  b.setOnClickListener(v -> action.run());
                  bar.addView(b, new LinearLayout.LayoutParams(0, -2, 1));
              }

              private void open(String text) {
                  if (text.startsWith("http://") || text.startsWith("https://")) web.loadUrl(text);
                  else if (text.contains(".") && !text.contains(" ")) web.loadUrl("https://" + text);
                  else web.loadUrl(HOME + "/?q=" + Uri.encode(text));
              }

              private void editor() {
                  EditText box = new EditText(this);
                  box.setText(code);
                  box.setMinLines(10);
                  new AlertDialog.Builder(this).setTitle("HTML / JS").setView(box)
                      .setPositiveButton("Run", (d, w) -> {
                          code = box.getText().toString();
                          web.loadDataWithBaseURL(null, code, "text/html", "utf-8", null);
                      })
                      .setNegativeButton("Close", null).show();
              }

              private void source() {
                  web.evaluateJavascript("document.documentElement.outerHTML", json -> {
                      String html;
                      try { html = String.valueOf(new JSONTokener(json).nextValue()); }
                      catch (Exception e) { html = json; }
                      if (html.length() > 20000) html = html.substring(0, 20000);
                      TextView t = new TextView(this);
                      t.setText(html);
                      t.setTextIsSelectable(true);
                      ScrollView s = new ScrollView(this);
                      s.addView(t);
                      new AlertDialog.Builder(this).setView(s)
                          .setPositiveButton("OK", null).show();
                  });
              }

              @Override
              public void onBackPressed() {
                  if (web.canGoBack()) web.goBack();
                  else super.onBackPressed();
              }
          }
          EOF
      - name: Build APK
        run: gradle :app:assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: KingBrowser-apk
          path: app/build/outputs/apk/debug/app-debug.apk
