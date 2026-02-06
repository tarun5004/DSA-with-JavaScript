# 📌 Async Basics in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

JavaScript **single-threaded** hai — matlab ek waqt mein ek hi kaam kar sakta hai. Toh agar koi kaam time le (API call, file read), toh baaki sab ruk jaayega? **NAHI!** Isliye **Asynchronous** programming hai.

Real life example:
- Tum restaurant mein **order dete ho** (async task start)
- Waiter ko bolke tum **phone chala rahe ho** (baaki kaam continue)
- Khana **ready hone pe** waiter laata hai (callback/promise resolved)
- Tumne wait mein time waste nahi kiya! 🎉

### 3 Ways to Handle Async:
```
Async
├── Callbacks     → Purana tarika (callback hell problem)
├── Promises      → Better tarika (.then/.catch)
└── Async/Await   → Sabse best tarika (ES2017) ✅
```

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- Event loop, callbacks — conceptual question
- Promise states — MCQs mein aata hai

### Genpact / Rubico:
- API calls handle karna — real job mein daily use
- `async/await` — modern codebase must
- Promise chaining — interview coding question

---

## 3️⃣ JavaScript Syntax & Example

### setTimeout & setInterval (Basic Async)
```javascript
console.log("Start");

setTimeout(() => {
  console.log("2 second baad!");
}, 2000);

console.log("End");

// Output: Start, End, 2 second baad!
// "End" PEHLE aaya! setTimeout async hai — wait nahi karta
```

### Callbacks
```javascript
function fetchData(callback) {
  setTimeout(() => {
    let data = { name: "Varun", age: 21 };
    callback(data);
  }, 1000);
}

fetchData(function(result) {
  console.log("Data mila:", result);
});
// 1 second baad: Data mila: { name: "Varun", age: 21 }
```

### Callback Hell (Problem!) ❌
```javascript
// Nested callbacks = CALLBACK HELL = pyramid of doom
getUser(function(user) {
  getOrders(user.id, function(orders) {
    getDetails(orders[0], function(details) {
      console.log(details);
      // Aur andar... aur andar... PAGAL HO JAOGE!
    });
  });
});
```

---

### Promises — Better Way ✅

```javascript
// Promise = ek promise jo future mein resolve ya reject hoga

let myPromise = new Promise((resolve, reject) => {
  let success = true;
  
  setTimeout(() => {
    if (success) {
      resolve("Data mil gaya! ✅");
    } else {
      reject("Error aa gaya! ❌");
    }
  }, 1000);
});

// Use karna
myPromise
  .then(result => console.log(result))    // Success
  .catch(error => console.log(error))     // Error
  .finally(() => console.log("Done!"));   // Hamesha chalega
```

**Promise States:**
| State | Meaning |
|-------|---------|
| **Pending** | Abhi result nahi aaya — wait karo |
| **Fulfilled** | Kaam ho gaya — resolve hua ✅ |
| **Rejected** | Error aa gaya — reject hua ❌ |

### Promise Chaining
```javascript
function step1() {
  return new Promise(resolve => {
    setTimeout(() => resolve("Step 1 done"), 500);
  });
}

function step2(prev) {
  return new Promise(resolve => {
    setTimeout(() => resolve(prev + " → Step 2 done"), 500);
  });
}

function step3(prev) {
  return new Promise(resolve => {
    setTimeout(() => resolve(prev + " → Step 3 done"), 500);
  });
}

step1()
  .then(result => step2(result))
  .then(result => step3(result))
  .then(result => console.log(result));
// "Step 1 done → Step 2 done → Step 3 done"
```

---

### Async/Await — Sabse Best Way ⭐

```javascript
// async function — hamesha Promise return karta hai
// await — Promise resolve hone ka wait karta hai

async function getData() {
  try {
    let result1 = await step1();
    console.log(result1);
    
    let result2 = await step2(result1);
    console.log(result2);
    
    let result3 = await step3(result2);
    console.log(result3);
  } catch (error) {
    console.log("Error:", error);
  }
}

getData();
```

> **Async/Await = Promises ke upar syntactic sugar.** 
> Same kaam, lekin code **synchronous jaisa dikhta** hai — padhna aasan hai!

---

### Promise.all — Sab ek saath (Parallel)
```javascript
let p1 = new Promise(resolve => setTimeout(() => resolve("A"), 1000));
let p2 = new Promise(resolve => setTimeout(() => resolve("B"), 2000));
let p3 = new Promise(resolve => setTimeout(() => resolve("C"), 1500));

Promise.all([p1, p2, p3]).then(results => {
  console.log(results); // ["A", "B", "C"] — 2 sec mein sab complete!
});
// Agar koi EK bhi reject ho → poora reject
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: `await` bina `async` ke use karna
```javascript
// ❌ GALAT
function getData() {
  let data = await fetchSomething(); // SyntaxError!
}

// ✅ SAHI
async function getData() {
  let data = await fetchSomething();
}
```

### ❌ Mistake 2: Error handling bhoolna
```javascript
// ❌ GALAT — error handle nahi kiya
async function getData() {
  let data = await fetch("https://api.example.com");
}

// ✅ SAHI — try-catch use karo
async function getData() {
  try {
    let data = await fetch("https://api.example.com");
  } catch (error) {
    console.log("Error:", error);
  }
}
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: Synchronous aur Asynchronous mein kya farak hai?**
> Synchronous = ek ke baad ek (blocking). Async = kaam parallel chalte hain (non-blocking).

### Medium:
**Q: Output batao:**
```javascript
console.log("1");
setTimeout(() => console.log("2"), 0);
console.log("3");
```
> Answer: `1, 3, 2`. setTimeout 0ms hone pe bhi async hai — event loop mein jaata hai!

### Company-focused:
**Q: (TCS) Promise.all aur Promise.race mein kya farak hai?**
> `Promise.all` — sab resolve hone ka wait karta hai
> `Promise.race` — jo pehle resolve/reject ho, woh le lo

---

## 6️⃣ Practice Problems

### Problem 1: Delayed greeting
```javascript
// Promise banao jo 2 second baad "Hello!" resolve kare
```
> 💡 Hint: `new Promise` + `setTimeout`

### Problem 2: Sequential async
```javascript
// 3 async functions ko sequence mein chalao using async/await
```
> 💡 Hint: `await` ek ke baad ek lagao

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** JavaScript single-threaded hai?
- (A) Haan ✅
- (B) Nahi
- (C) Depend karta hai
- (D) Sirf browser mein

**Q2:** Promise ke kitne states hain?
- (A) 2
- (B) 3 ✅ (pending, fulfilled, rejected)
- (C) 4
- (D) 1

**Q3:** `async` function hamesha kya return karta hai?
- (A) undefined
- (B) Object
- (C) Promise ✅
- (D) String

**Q4:** `await` kahan use hota hai?
- (A) Kisi bhi function mein
- (B) Sirf async function mein ✅
- (C) Sirf loop mein
- (D) Global scope mein

**Q5:** `setTimeout(() => {}, 0)` — yeh turant chalega?
- (A) Haan, 0ms hai toh turant
- (B) Nahi, event loop mein jaayega ✅
- (C) Error aayega
- (D) Depend karta hai

---

## 8️⃣ Quick Revision Summary

```
✅ JS single-threaded hai — async se non-blocking hota hai
✅ Callbacks → Promises → Async/Await (evolution)
✅ Callback Hell = nested callbacks (avoid karo)
✅ Promise states: Pending, Fulfilled, Rejected
✅ .then() = success, .catch() = error, .finally() = always
✅ async/await = cleanest syntax (try-catch for errors)
✅ await sirf async function mein chalta hai
✅ Promise.all = sab parallel, Promise.race = pehla winner
✅ setTimeout(fn, 0) bhi async hai — event loop mein jaata hai
```

---

> 🎉 **JS Fundamentals Complete!**
>  
> ⏭️ **Next:** [../01_DSA_BASICS/01_time_complexity.md](../01_DSA_BASICS/01_time_complexity.md) — Ab DSA shuru karo!
