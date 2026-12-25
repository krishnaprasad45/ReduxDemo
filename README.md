# 🧠 Redux Toolkit Demo

A beginner-friendly React project that shows how to set up and use Redux with `@reduxjs/toolkit`.

## 🚀 Features

- **Counter:** increase, decrease and reset a number
- **User profile:** update and reset a profile through a form
- One Redux slice for each feature
- Simple interface with no design libraries

## 🏗️ Project structure

```
src/
├── redux/
│   ├── store.js          # Creates the Redux store
│   ├── counterSlice.js   # Counter state and actions
│   └── userSlice.js      # User profile state and actions
├── App.js                # Reads the state and dispatches actions
└── index.js              # Starts the app
```

## ⚙️ Getting started

```bash
git clone https://github.com/krishnaprasad45/ReduxDemo.git
cd ReduxDemo
npm install
npm start
```

## 💡 What you will learn

1. How to create a store with `configureStore`
2. How to write a slice with `createSlice`
3. How to read state with `useSelector`
4. How to update state with `useDispatch`

## 🧩 Built with

React, Redux Toolkit and React Redux

## Author

**Krishna Prasad C**, Software Engineer
