# React Native Test App

A comprehensive React Native application built with Expo Router that demonstrates core React Native concepts including navigation, API integration, state management, and styling.

## 🚀 Features

### 1. **Login Screen**
- Two TextInput fields (Email, Password)
- Form validation with error handling
- Login button displays alert with entered values
- Modern UI with proper styling

### 2. **API Integration - Posts List**
- Fetches posts from JSONPlaceholder API
- Displays posts in a FlatList with title and body
- Loading states with ActivityIndicator
- Touch navigation to post details
- Error handling for API calls

### 3. **Navigation**
- **Expo Router** implementation
- Tab-based navigation with 4 screens:
  - Home (Login Screen)
  - Explore (Default)
  - Posts (API List)
  - Counter (Counter App)
- Stack navigation for post details
- Smooth transitions and proper routing

### 4. **Counter App**
- Simple counter using useState hook
- Increment (+) and Decrement (–) buttons
- Reset functionality
- Large, centered counter display
- Modern button design with shadows

### 5. **Styling & Layout**
- **Flexbox** layout design
- Consistent header and footer across all screens
- Modern UI with shadows and rounded corners
- Responsive design for all screen sizes
- StyleSheet for optimized styling
- Color scheme with blue primary color

## 📱 Screens

1. **Home Screen** - Login form with navigation info
2. **Posts Screen** - API data display with FlatList
3. **Post Detail Screen** - Full post details with scroll
4. **Counter Screen** - Interactive counter application

## 🛠️ Technical Implementation

### **Architecture**
- **Functional Components** with React Hooks
- **Expo Router** for navigation (not React Navigation)
- **TypeScript** for type safety
- **Axios** for API calls
- **StyleSheet** for styling

### **State Management**
- `useState` for local component state
- Proper state updates and re-renders
- Loading and error states

### **Navigation Structure**
```
app/
├── _layout.tsx (Root Stack Navigator)
├── (tabs)/
│   ├── _layout.tsx (Tab Navigator)
│   ├── index.tsx (Home/Login)
│   ├── explore.tsx (Default)
│   ├── posts.tsx (API List)
│   └── counter.tsx (Counter App)
└── post-detail.tsx (Stack Screen)
```

## 🎯 Requirements Fulfilled

✅ **Login Screen** - Two TextInputs with validation and alert  
✅ **API List** - Fetches from JSONPlaceholder, displays in FlatList  
✅ **Navigation** - Expo Router with tab and stack navigation  
✅ **Counter App** - useState with increment/decrement buttons  
✅ **Styling** - Flexbox layout with header, content, footer  
✅ **Functional Components + Hooks** - All components use hooks  
✅ **StyleSheet** - Proper styling implementation  
✅ **Clean Code** - Well-structured, readable code  

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Expo CLI
- iOS Simulator or Android Emulator

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd react-native-test-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Run on device/simulator**
   - Press `i` for iOS simulator
   - Press `a` for Android emulator
   - Scan QR code with Expo Go app

## 📦 Dependencies

- **expo-router** - File-based routing
- **axios** - HTTP client for API calls
- **react-native** - Core React Native library
- **@expo/vector-icons** - Icon library
- **expo** - Expo SDK

## 🎨 UI/UX Features

- **Consistent Design** - Unified color scheme and typography
- **Modern Interface** - Clean, professional appearance
- **Responsive Layout** - Works on all screen sizes
- **Smooth Animations** - Native transitions
- **Loading States** - User feedback during API calls
- **Error Handling** - Graceful error management

## 📱 App Flow

1. **Start** → Home Screen (Login)
2. **Login** → Alert with credentials
3. **Navigate** → Use tabs to switch between screens
4. **Posts** → View API data, tap for details
5. **Counter** → Interactive counter app
6. **Details** → Full post information

## 🔧 Development

### Code Structure
- **Components** - Reusable UI components
- **Screens** - Main application screens
- **Styles** - Centralized styling
- **Types** - TypeScript interfaces
- **Navigation** - Route configuration

### Best Practices
- TypeScript for type safety
- Functional components with hooks
- Proper error handling
- Clean code organization
- Responsive design
- Performance optimization

## 📄 License

This project is created for educational purposes and demonstrates React Native best practices.

## 👨‍💻 Author

Created as a comprehensive React Native test application showcasing core concepts and modern development practices.

---

**Note**: This app uses Expo Router instead of React Navigation as specified in the requirements, providing a more modern file-based routing approach that's easier to maintain and understand.