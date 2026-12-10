# বন্ধুদের আড্ডা (উন্নত ভার্সন)

রিয়েল-টাইম চ্যাট অ্যাপ — GitHub Pages + Firebase Firestore দিয়ে তৈরি।

## নতুন ফিচারসমূহ

- 🌙 / ☀️ **ডার্ক মোড টগল**
- 🗑️ **নিজের মেসেজ ডিলিট** (মেসেজের উপর হোভার বা ট্যাপ করলে × বাটন দেখা যাবে)
- ✍️ **টাইপিং ইন্ডিকেটর** — কেউ লিখলে “নাম লিখছে...” দেখায়
- 🟢 **অনলাইন ইউজার লিস্ট** — কে কে রুমে আছে তা দেখা যায়
- 🎲 **র‍্যান্ডম কোড জেনারেটর**
- 📋 **কোড কপি বাটন**
- আরও সুন্দর ও মোবাইল-ফ্রেন্ডলি UI

## কীভাবে ব্যবহার করবে

1. এই `index.html` ফাইলটি তোমার GitHub রিপোজিটরিতে আপলোড/রিপ্লেস করো  
   (বর্তমান রিপো: `City-of-thakurgaon-`)

2. Firebase কনফিগ আগের মতোই রাখা আছে। যদি নতুন প্রজেক্ট ব্যবহার করতে চাও, তাহলে `firebaseConfig` অংশটা পরিবর্তন করো।

3. **Firestore Security Rules** (গুরুত্বপূর্ণ):

Firebase Console → Firestore → Rules এ গিয়ে নিচের রুলস দাও (টেস্টের জন্য):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /rooms/{roomId}/{document=**} {
      allow read, write: if true;
    }
  }
}
```

> প্রোডাকশনে আরও সিকিউর রুলস ব্যবহার করবে।

4. GitHub Pages চালু থাকলে লিংক ওপেন করে ব্যবহার করো।

## লিংক

https://ssamidul806a-oss.github.io/City-of-thakurgaon-/
