জামিয়া সিদ্দিকীয়া — PWA ফাইল

ফাইলগুলো একই ওয়েবসাইটের root/folder-এ একসঙ্গে আপলোড করুন:
- index.html
- manifest.webmanifest
- service-worker.js
- icons/icon-192.png
- icons/icon-512.png

গুরুত্বপূর্ণ:
1) HTTPS ঠিকানায় হোস্ট করতে হবে।
2) manifest.webmanifest ও service-worker.js যেন index.html-এর একই ফোল্ডারে থাকে।
3) Chrome-এ সাইট খুলে মেনু (⋮) থেকে “Install app” / “অ্যাপ ইনস্টল করুন” নির্বাচন করুন।
4) সব ফাইল একসঙ্গে একই path-এ আপলোড না করলে install কাজ করবে না।
5) পেজের মূল কনটেন্ট ও WordPress/API-ভিত্তিক অংশের জন্য ইন্টারনেট প্রয়োজন; service worker মূল পেজ ও app icon cache করে।
