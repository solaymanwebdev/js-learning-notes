# JavaScript Learning Notes

## 📌 Variables

- let = পরিবর্তনযোগ্য value রাখার জন্য ব্যবহার হয়
- const = যেই value পরিবর্তন হবে না তার জন্য ব্যবহার হয়
- var = পুরাতন পদ্ধতি, এখন ব্যবহার করা হয় না

## 📌 DOM Text পরিবর্তন করা

document.getElementById("id").textContent = "value";

- প্রথমে getElementById দিয়ে HTML element খুঁজে বের করা হয়
- তারপর .textContent দিয়ে সেই element এর ভেতরে টেক্সট বসানো হয়
- Template literal ব্যবহার করে variable বসানো যায়, যেমন: ${variableName}

Real example: Profile card এ নাম, বয়স, স্কিল দেখানো হয়েছে এই পদ্ধতিতে

## 📌 Arithmetic Operators

- `+` যোগ, `-` বিয়োগ, `*` গুণ, `/` ভাগ, `%` ভাগশেষ, `**` পাওয়ার
- Compound Operators (শর্টকাট): `+=`, `-=`, `*=`, `/=`, `%=`, `**=`
  - উদাহরণ: `count += 1` মানে `count = count + 1`
- Increment/Decrement: `++` (১ বাড়ানো), `--` (১ কমানো)
  - শুধু ১ বাড়ানো/কমানোর জন্যই কাজ করে
- Precedence (হিসাবের ক্রম): `()` → `**` → `* / %` → `+ -`
  - একাধিক operator থাকলে সবসময় `()` দিয়ে স্পষ্ট করে লেখা ভালো practice

Real example: Shopping cart এ Price × Quantity দিয়ে total বের করা,
Age calculator এ current year - birth year করে বয়স বের করা