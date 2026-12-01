# RK PANEL — GitHub + Firebase starter

এই প্যাকেজে আছে:
- `index.html` — তোমার দেওয়া RK PANEL ডিজাইন, Firebase থেকে Notice/App info/4 Smartlinks লোড করে।
- `admin.html` — Email/Password Admin Login, Notice ও app info edit, চারটি Smartlink edit, APK upload।
- `firebase-config.js` — Firebase Web config বসানোর জায়গা।
- `firestore.rules` ও `storage.rules` — Admin allowlist-ভিত্তিক security rules।

## গুরুত্বপূর্ণ
এটি starter project; Firebase project তৈরি, config বসানো, Rules publish এবং প্রথম admin account allowlist না করা পর্যন্ত live কাজ করবে না।
GitHub Pages PHP চালায় না; তাই Firebase backend ব্যবহৃত হয়েছে।
Firebase-এর Spark plan-এ Firestore/Auth-এর কিছু no-cost quota আছে। Cloud Storage-এর availability/quotas/billing bucket ও project অনুযায়ী যাচাই করো। APK upload চালু করার আগে billing enable করতে বললে কোনো payment method যোগ করবে না—অভিভাবকের সঙ্গে খরচ ও সীমা যাচাই করো। চাইলে শুরুতে অন্য HTTPS APK URL `apkUrl` ঘরে বসিয়ে upload ছাড়াই চালাতে পারো।

## Setup (মোবাইল থেকেও করা যায়)
1. Firebase Console-এ নতুন project তৈরি করো।
2. Project settings > Your apps > Web app তৈরি করে config কপি করো।
3. `firebase-config.js`-এ placeholder-গুলো নিজের config দিয়ে বদলাও।
4. Authentication > Sign-in method-এ Email/Password enable করো।
5. Authentication > Users থেকে নিজের admin email/password account তৈরি করো।
6. Users তালিকা থেকে ওই user-এর UID কপি করো।
7. Firestore Database তৈরি করো। Rules tab-এ `firestore.rules`-এর নিয়ম publish করো।
8. Firestore Data-তে collection `admins`, document ID হিসেবে ওই UID তৈরি করো; field `role` (string) = `admin` দাও। এই allowlist document public website থেকে তৈরি করা যাবে না।
9. Storage দরকার হলে Firebase Storage setup করে `storage.rules` publish করো। Storage setup-এ billing চাইলে থেমে যাও; কোনো payment details দিও না।
10. GitHub repository-তে `index.html`, `admin.html`, `firebase-config.js` এবং Rules files upload করো। Settings > Pages থেকে Deploy from branch চালু করো।
11. `https://YOUR-USERNAME.github.io/YOUR-REPO/admin.html` খুলে admin email/password দিয়ে login করো।
12. Notice, app details, links বদলে Save Changes চাপো। APK upload করতে Storage সক্রিয় থাকতে হবে; বিকল্পভাবে নিজের নিয়ন্ত্রণে থাকা HTTPS APK URL বসাও।

## Security notes
- Admin account-এর UID শুধু তুমি এবং অভিভাবক জানো; password কারও সঙ্গে শেয়ার করবে না।
- Firebase Web config public হওয়াই স্বাভাবিক; security Rules-ই database/storage access রক্ষা করে।
- Rules-এ allowlist ছাড়া কোনো user settings বদলাতে পারবে না।
- APK public download link হলে অন্যরাও সেটি share করতে পারবে; এটি DRM/কপি-প্রতিরোধ নয়।
- বর্তমান starter-এ global verified analytics নেই। Client-side click count সহজে জাল করা যায়; নির্ভরযোগ্য count-এর জন্য rate-limited server-side endpoint/Cloud Function পরে যোগ করতে হবে।
- শুধু নিজের তৈরি বা বিতরণের অনুমতি আছে এমন APK আপলোড করো।
