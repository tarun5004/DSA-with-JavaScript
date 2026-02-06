# 📌 Objects in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Object** = ek **Aadhar Card** jaisa — usme tumhari saari details hain as **key-value pairs**.

```javascript
let aadhar = {
  name: "Varun",       // key: value
  age: 21,
  city: "Delhi"
};
```

- **Key** = label (naam, age, city)
- **Value** = actual data ("Varun", 21, "Delhi")
- Object real duniya ki cheezein represent karta hai

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- API responses JSON (objects) mein aati hain
- Object manipulation DSA mein maps/hash ke base mein hai

### Genpact / Rubico:
- Object destructuring — modern JS mein must
- `this` keyword — tricky interview question
- Object methods — coding rounds mein use hota hai

---

## 3️⃣ JavaScript Syntax & Example

### Creating Objects
```javascript
// Object Literal (BEST ✅)
let student = {
  name: "Varun",
  age: 21,
  branch: "MCA",
  marks: [85, 90, 78],
  address: {
    city: "Delhi",
    pin: 110001
  }
};
```

### Accessing Properties
```javascript
// Dot notation (zyada use hota hai)
console.log(student.name);        // "Varun"
console.log(student.address.city); // "Delhi"

// Bracket notation (dynamic keys ke liye)
console.log(student["name"]);     // "Varun"

let key = "age";
console.log(student[key]);        // 21 (variable se key)
```

### Adding / Modifying / Deleting
```javascript
let car = { brand: "Maruti", model: "Swift" };

// Add
car.color = "Red";        // { brand: "Maruti", model: "Swift", color: "Red" }

// Modify
car.model = "Baleno";     // model changed

// Delete
delete car.color;         // color property hata di
```

### Object Methods (Functions inside Objects)
```javascript
let calculator = {
  add: function(a, b) {
    return a + b;
  },
  // Short syntax (ES6)
  subtract(a, b) {
    return a - b;
  }
};

console.log(calculator.add(5, 3));      // 8
console.log(calculator.subtract(10, 4)); // 6
```

### Looping Through Objects
```javascript
let person = { name: "Varun", age: 21, city: "Delhi" };

// for...in
for (let key in person) {
  console.log(`${key}: ${person[key]}`);
}
// name: Varun, age: 21, city: Delhi

// Object.keys() — array of keys
console.log(Object.keys(person));   // ["name", "age", "city"]

// Object.values() — array of values
console.log(Object.values(person)); // ["Varun", 21, "Delhi"]

// Object.entries() — array of [key, value] pairs
console.log(Object.entries(person));
// [["name","Varun"], ["age",21], ["city","Delhi"]]
```

### Object Destructuring (ES6) ⭐
```javascript
let user = { name: "Varun", age: 21, city: "Delhi" };

// Purana tarika
let name1 = user.name;
let age1 = user.age;

// Naya tarika (Destructuring) ✅
let { name, age, city } = user;
console.log(name); // "Varun"
console.log(age);  // 21

// Rename karte hue
let { name: userName, age: userAge } = user;
console.log(userName); // "Varun"

// Default value
let { phone = "N/A" } = user;
console.log(phone); // "N/A" (property tha hi nahi)
```

### Spread Operator with Objects
```javascript
let obj1 = { a: 1, b: 2 };
let obj2 = { c: 3, d: 4 };

// Merge
let merged = { ...obj1, ...obj2 };
console.log(merged); // { a: 1, b: 2, c: 3, d: 4 }

// Copy
let copy = { ...obj1 };
copy.a = 100;
console.log(obj1.a); // 1 (original safe!)
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: Object copy by reference
```javascript
let a = { x: 10 };
let b = a;      // Reference copy — dono SAME object point karte hain!
b.x = 99;
console.log(a.x); // 99 ← a bhi change ho gaya!

// ✅ SAHI — Spread se copy karo
let c = { ...a };
c.x = 50;
console.log(a.x); // 99 (unchanged)
```

### ❌ Mistake 2: Dot notation mein variable use karna
```javascript
let key = "name";
let obj = { name: "Varun" };

console.log(obj.key);   // undefined ← "key" naam ki property dhundh raha!
console.log(obj[key]);  // "Varun" ✅
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: Object mein property kaise add/delete karte hain?**
> Add: `obj.newKey = value;` Delete: `delete obj.key;`

### Medium:
**Q: Shallow copy aur Deep copy mein kya farak hai?**
> Shallow: Sirf first level copy. Nested objects still reference share karte hain.
> Deep: Pura naya copy — `JSON.parse(JSON.stringify(obj))` ya `structuredClone(obj)`

### Company-focused:
**Q: (Genpact) Output batao:**
```javascript
const obj = { a: 1 };
obj.b = 2;
console.log(obj);
```
> `{ a: 1, b: 2 }`. `const` reference lock karta hai, properties add/modify ho sakti hain!

---

## 6️⃣ Practice Problems

### Problem 1: Student report card
```javascript
// Object banao: name, marks (array), aur ek method getAverage()
```
> 💡 Hint: marks.reduce() use karo average ke liye

### Problem 2: Object merge
```javascript
// 2 objects merge karo bina spread ke (loop use karo)
```
> 💡 Hint: `for...in` loop se keys copy karo

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** Object ki property access karne ka kaunsa tarika dynamic key ke liye sahi hai?
- (A) obj.key
- (B) obj[key] ✅
- (C) obj->key
- (D) obj::key

**Q2:** `Object.keys({a:1, b:2})` kya return karta hai?
- (A) [1, 2]
- (B) ["a", "b"] ✅
- (C) {a, b}
- (D) undefined

**Q3:** `const obj = {}; obj.x = 5;` — yeh code chalega?
- (A) Nahi, const hai
- (B) Haan, chalega ✅
- (C) Error
- (D) Depend karta hai

**Q4:** Object destructuring mein default value kaise dete hain?
- (A) `let { x: 5 } = obj`
- (B) `let { x = 5 } = obj` ✅
- (C) `let { x || 5 } = obj`
- (D) `let { x ?? 5 } = obj`

**Q5:** `delete obj.key` kya return karta hai?
- (A) Deleted value
- (B) true ✅
- (C) undefined
- (D) The object

---

## 8️⃣ Quick Revision Summary

```
✅ Object = key-value pairs { key: value }
✅ Access: obj.key (dot) ya obj["key"] (bracket)
✅ Dynamic key → bracket notation use karo
✅ Object methods: functions inside object
✅ for...in — keys pe loop
✅ Object.keys(), .values(), .entries()
✅ Destructuring: let { name, age } = obj
✅ Spread copy: let copy = { ...obj }
✅ const object → properties change ho sakti hain
✅ Objects reference se copy hote hain — spread/clone use karo
```

---

> ⏭️ **Next:** [09_strings.md](./09_strings.md) — Strings seekho!
