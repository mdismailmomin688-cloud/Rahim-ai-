RAHIM AI — Android project

গুরুত্বপূর্ণ:
- এটি Android Studio/Gradle দিয়ে APK বানানোর source project; APK ফাইল আগে থেকে তৈরি নয়।
- Gemini API key ছাড়া AI chat চলবে না। API key নিজের ফোনে অ্যাপের API Key বাটনে দিন।
- API key কাউকে দেবেন না; এই demo-তে key সরাসরি ফোনের WebView-তে রাখা হয়, production app-এর জন্য secure backend দরকার।
- Gemini API-এর model availability, free quota ও Google-এর শর্ত পরিবর্তিত হতে পারে।
- Voice recognition Android System/WebView-এর উপর নির্ভর করে। Flashlight-এর জন্য permission/device support লাগে।
- Image/video generation, call/SMS, alarms, full device automation এখনো যুক্ত নয়। এই build-এ chat, text-to-speech (supported WebView), voice input (supported WebView) ও flashlight prototype আছে।

APK তৈরি করার সহজ cloud পদ্ধতি:
1. ZIP extract করুন।
2. GitHub-এ নতুন repository তৈরি করুন।
3. সব project file upload করুন (hidden .github folder-সহ)।
4. Repository > Actions > “Build RAHIM AI APK” > Run workflow চাপুন।
5. Build শেষ হলে workflow run-এর নিচে Artifacts থেকে RAHIM-AI-debug-apk ডাউনলোড করুন।
6. ZIP extract করে app-debug.apk ফোনে নিন, তারপর Android-এর “Install unknown apps” অনুমতি দিয়ে install করুন।

স্থানীয়ভাবে:
Android Studio-তে folder open করে Gradle sync করুন এবং Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।

Gemini API key:
Google AI Studio-তে API key তৈরি করুন। Free tier availability এবং model access account/region অনুযায়ী বদলাতে পারে।
