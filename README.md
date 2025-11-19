1. What are some differences between interfaces and types in TypeScript?


ইন্টারফেস এবং type দুইটাই ব্যবহার করা হয় ডাটার টাইপ নির্ধারণের জন্য।  দুইটাই অনেকটা ব্লুপ্রিন্ট হিসেবে কাজ করে। 

interface User {
  name: string;
  age: number;
}

type User = {
  name: string;
  age: number;
}; 


 অন্যদিকে টাইপ দিয়ে আমরা ইউনিয়ন ইন্টার সেকশন এবং প্রিমিটিভ বেলুজ ডিক্লেয়ার করা যায়।  


type Status = "success" | "error" | "loading";
type Person = { name: string } & { age: number };
type ID = number; 


তাদের মধ্যে মূল পার্থক্য হল,  ইন্টারফেস রিওপেন করা যায় মানে একবার ডিক্লেয়ার করার পর সেটা আবার এক্সটেন্ডেড করা যায় টাইপের ক্ষেত্রে সেটা পারা যায় না। ইন্টারফেস মূলত অবজেক্ট এর ক্ষেত্রে বেশি ব্যবহৃত হয়।।

 interface User {
  name: string;
}

interface User {
  age: number;
}

then 


What is the use of the keyof keyword in TypeScript? Provide an example.

keyof মূলত একটি অবজেক্ট থেকে কিগুলো   নিয়ে একটা ইউনিয়ন টাইপসের মতো করে তৈরি করে দেয়।  তার মাধ্যমে সে valid কি গুলো শুধু  pass করে .

interface User {
id: number
  name: string;
  age: number;
  email: string
}

type UserKeys = keyof User;

UserKeys = "id" | "name" | "age" | "email"