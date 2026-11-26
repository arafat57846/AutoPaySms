# Auto Pay SMS (Firebase ছাড়া, API ভিত্তিক)

bKash / Nagad / Rocket(16216) থেকে SMS এলে অ্যাপ এই লিংকে পাঠায়:

    {API URL}?key={key}&message={পুরো SMS, URL-encoded}

## APK বানানোর উপায়
1. Android Studio-তে এই ফোল্ডার Open করুন → Build > Build APK(s)
   অথবা
2. GitHub-এ আপলোড করুন → Actions ট্যাবে "Build APK" চলবে → Artifacts থেকে APK নামান।

## ব্যবহার
- অ্যাপ খুলে URL ও Key বসিয়ে "সেভ / আপডেট" চাপুন (পরে যেকোনো সময় বদলানো যাবে)
- SMS পারমিশন দিন, ব্যাটারি অপ্টিমাইজেশন বন্ধ করুন
- ইন্টারনেট না থাকলে মেসেজ কিউতে থাকে, নেট এলে নিজে থেকে আবার পাঠায়
