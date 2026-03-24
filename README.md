# React Native architecture: JavaScript thread, UI thread, bridge:
- JavaScript Thread: 
-The JavaScript Thread is responsible for executing all React and JavaScript logic in a React Native application. It processes the code 
written by developers and manages the component hierarchy and application behaviour.
This thread handles React component logic, event handling, and application state updates.
It creates and manages the component hierarchy based on the written JavaScript code.
After execution, the processed data is sent to the Native Modules and other threads for optimization and UI rendering.

- React native UI Thread (Main thread): 
-This is the primary thread responsible for executing synchronous operations and updating the user interface. 
It is called the UI thread because it directly handles rendering components and displaying changes on the screen.
This thread receives processed layout data from the Shadow Thread and applies it to the UI.
It handles platform-specific rendering tasks such as measure, layout, and draw events in Android.
Any visual updates, animations, or UI changes are finally executed on this thread and shown to the user.

- Bridge:
-At its heart, React Native operates through a communication layer that connects JavaScript to native code, often called the bridge. Here’s how it works:
1.The JavaScript thread takes care of the business logic, UI layouts, and event handling.
2.On the native side (whether it’s Android or iOS), it’s all about rendering, animations, and accessing device APIs.
3.The bridge plays a crucial role by serializing data between these two realms, allowing JavaScript to command native views and get responses back.
While this setup is what gives React Native its ability to work across platforms, it does come with some drawbacks, particularly in terms of speed. Each interaction, 
like pressing a button or scrolling, has to go through the bridge, which can lead to performance lags.

# JSX in mobile rendering:
- In React Native development, JSX is utilized to define the user interface of mobile applications.
JSX stands for JavaScript XML, allowing you to write UI components that look similar to XML or HTML in their structure but work within the JavaScript environment. 
React Native transforms JSX into native components that are displayed on the mobile device. JSX can be combined seamlessly with JavaScript, which makes for a powerful programming environment.
JSX (JavaScript XML) is a syntax used in React that looks like HTML but is actually JavaScript.
JSX is used to define UI in React. In mobile rendering, JSX is first converted into JavaScript. In React (web), it renders HTML in the mobile browser using React DOM. In React Native, 
JSX renders native mobile UI components like View and Text, which directly display on Android or iOS devices.
- example:
const element = <h1>Hello World</h1>;
JSX is not understood directly by browsers or mobile devices — it must be converted into JavaScript first.

Full Example:
//App.js
import React from "react";

function App() {
  return (
    <div style={{ textAlign: "center", marginTop: "50px" }}>
      <h1>Hello Mobile Web</h1>
      <p>This is JSX rendering on mobile browser</p>
      <button onClick={() => alert("Button Clicked!")}>
        Click Me
      </button>
    </div>
  );
}

export default App;

//index.js
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<App />);


# Core components: View, Text, Image, ScrollView:
- React Native has many Core Components for everything from controls to activity indicators. You can find them all documented in the API section. You will mostly work with the
- following Core Components:

React Native UI       Android View    	 iOS View	        Web Analog	                        Description
Component
- <View>:	            <ViewGroup>	      <UIView>	    A non-scrolling <div>	       A container that supports layout with flexbox, style, some touch handling, and accessibility controls
- <Text>:	            <TextView>	    <UITextView>  	      <p>	                   Displays, styles, and nests strings of text and even handles touch events
- <Image>:          	<ImageView>	    <UIImageView>	       <img>                   Displays different types of images
- <ScrollView>:     	<ScrollView>   	<UIScrollView>      	<div>	                 A generic scrolling container that can contain multiple components and views


# Flexbox differences between React Web vs React Native:
Feature                                       	React Native	                                   React Web 
Platform                              	Primarily for mobile app development.       	  Primarily for web app development.
Development Environment 	              Requires installation of mobile SDKs.        	  Requires only a web browser.
User Interface                         	Native components for UI rendering.	            DOM-based rendering for UI.
Language	                              Uses JavaScript or TypeScript.	                Uses JavaScript or TypeScript.
Components	                            Different set of components for mobile.     	  Comprehensive set for web development.
Styling	                                Uses Flexbox layout for styling.	              Supports CSS for styling components.
Navigation	                            Navigation handled with Navigator API.      	  Routing handled with React Router.
Performance	                            Compiled to native code for performance.     	  Relies on browser's rendering engine.
Access to Device APIs	                  Direct access to device APIs.	                  Limited access, requires libraries.
Debugging	                              Debugging through IDE or Chrome DevTools.   	  Debugging through browser's DevTools.


# Metro bundler & hot reload pipeline:
-Metro is a JavaScript bundler for React Native. It’s a tool that prepares your React Native app’s code for the phone to understand. It’s fast, simple, 
and knows how to handle images, fonts, and native stuff out of the box.
Metro Bundler is the default JavaScript bundler in React Native that transforms, bundles, and serves application code to the mobile device. It converts JSX into 
JavaScript, manages dependencies, and supports fast refresh for real-time updates during development.
Metro has three separate stages in its bundling process:
1.Resolution
2.Transformation
3.Serialization

1.Resolution
Metro needs to build a graph of all the modules that are required from the entry point. To find which file is required from another file Metro uses a resolver. 
In reality this stage happens in parallel with the transformation stage.

2.Transformation
All modules go through a transformer. A transformer is responsible for converting (transpiling) a module to a format that is understandable by the target platform 
(eg. React Native). Transformation of modules happens in parallel based on the amount of cores that you have.

3.Serialization
As soon as all the modules have been transformed they will be serialized. A serializer combines the modules to generate one or multiple bundles. A bundle is literally 
a bundle of modules combined into a single JavaScript file.

-Hot Reload (Fast Refresh) is a feature that updates your app instantly when you change code, without restarting the whole app.
The hot reload pipeline in React Native detects code changes, recompiles only the modified parts using Metro Bundler, and instantly updates the UI without restarting the application. 
It improves development speed by providing real-time feedback.
Hot reload is one of the most impactful features for developer productivity. Instead of manually restarting your application after every code change, hot reload automatically detects 
modifications and updates your running application - often in milliseconds. This guide walks you through implementing hot reload configuration from scratch, covering file watchers, 
state preservation, partial updates, module replacement, and error recovery.


# Build first screen with View/Text:
//App.js
import React from "react";
import { SafeAreaView } from "react-native";
import HomeScreen from "./screens/HomeScreen";

export default function App() {
  return (
    <SafeAreaView style={{ flex: 1 }}>
      <HomeScreen />
    </SafeAreaView>
  );
}

//screens/HomeScreen.js 
import React from "react";
import { View, Text } from "react-native";
import styles from "../styles/styles";
import Card from "../components/Card";

export default function HomeScreen() {
  return (
    <View style={styles.container}>
      
      <Text style={styles.title}>Welcome </Text>
      <Text style={styles.subtitle}>
        Strong React Native Example using View & Text
      </Text>

      <Card text="Learn React Native" />
      <Card text="Build Mobile Apps" />
      <Card text="Practice Daily" />

    </View>
  );
}

//components/Card.js
import React from "react";
import { View, Text } from "react-native";
import styles from "../styles/styles";

export default function Card({ text }) {
  return (
    <View style={styles.card}>
      <Text style={styles.cardText}>{text}</Text>
    </View>
  );
}

//styles/styles.js
import { StyleSheet } from "react-native";

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
    backgroundColor: "#eef2f5",
    padding: 20,
  },

  title: {
    fontSize: 26,
    fontWeight: "bold",
    marginBottom: 8,
  },

  subtitle: {
    fontSize: 16,
    marginBottom: 20,
    color: "#555",
    textAlign: "center",
  },

  card: {
    width: "90%",
    padding: 15,
    backgroundColor: "#4CAF50",
    marginVertical: 8,
    borderRadius: 10,
  },

  cardText: {
    color: "#fff",
    fontSize: 16,
    textAlign: "center",
  },
});

export default styles;


# Create reusable components for mobile:
//App.js
import React from "react";
import { SafeAreaView } from "react-native";
import Dashboard from "./screens/Dashboard";

export default function App() {
  return (
    <SafeAreaView style={{ flex: 1 }}>
      <Dashboard />
    </SafeAreaView>
  );
}

//screens/Dashboard.js
import React from "react";
import { View } from "react-native";
import Header from "../components/Header";
import InfoCard from "../components/InfoCard";
import ButtonBox from "../components/ButtonBox";
import styles from "../styles/styles";

export default function Dashboard() {
  return (
    <View style={styles.container}>
      
      <Header title="Dashboard" />

      <InfoCard title="Users" value="1200" />
      <InfoCard title="Orders" value="350" />
      <InfoCard title="Revenue" value="Rs.5000" />

      <ButtonBox text="Get Started" />

    </View>
  );
}

//components/Header.js
import React from "react";
import { View, Text } from "react-native";
import styles from "../styles/styles";

export default function Header({ title }) {
  return (
    <View style={styles.header}>
      <Text style={styles.headerText}>{title}</Text>
    </View>
  );
}

//components/InfoCard.js
import React from "react";
import { View, Text } from "react-native";
import styles from "../styles/styles";

export default function InfoCard({ title, value }) {
  return (
    <View style={styles.card}>
      <Text style={styles.cardTitle}>{title}</Text>
      <Text style={styles.cardValue}>{value}</Text>
    </View>
  );
}

//components/ButtonBox.js
import React from "react";
import { View, Text, TouchableOpacity } from "react-native";
import styles from "../styles/styles";

export default function ButtonBox({ text }) {
  return (
    <TouchableOpacity style={styles.button}>
      <Text style={styles.buttonText}>{text}</Text>
    </TouchableOpacity>
  );
}

//styles/styles.js
import { StyleSheet } from "react-native";

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: "#f4f6f8",
  },

  header: {
    padding: 15,
    backgroundColor: "#2196F3",
    borderRadius: 10,
    marginBottom: 15,
  },

  headerText: {
    color: "#fff",
    fontSize: 20,
    fontWeight: "bold",
    textAlign: "center",
  },

  card: {
    backgroundColor: "#fff",
    padding: 15,
    borderRadius: 10,
    marginBottom: 10,
    elevation: 3,
  },

  cardTitle: {
    fontSize: 16,
    color: "#555",
  },

  cardValue: {
    fontSize: 20,
    fontWeight: "bold",
  },

  button: {
    marginTop: 20,
    backgroundColor: "#4CAF50",
    padding: 15,
    borderRadius: 10,
    alignItems: "center",
  },

  buttonText: {
    color: "#fff",
    fontSize: 16,
    fontWeight: "bold",
  },
});

export default styles;


# Practice RN Flexbox layouts:
//App.js
import React from "react";
import { SafeAreaView } from "react-native";
import FlexPractice from "./screens/FlexPractice";

export default function App() {
  return (
    <SafeAreaView style={{ flex: 1 }}>
      <FlexPractice />
    </SafeAreaView>
  );
}

//screens/FlexPractice.js
import React from "react";
import { View, Text } from "react-native";
import Box from "../components/Box";
import styles from "../styles/styles";

export default function FlexPractice() {
  return (
    <View style={styles.container}>

      <Text style={styles.title}>Flexbox Practice</Text>

      {/* Row Layout */}
      <Text style={styles.subtitle}>Row (flexDirection: row)</Text>
      <View style={styles.row}>
        <Box label="1" />
        <Box label="2" />
        <Box label="3" />
      </View>

      {/* Column Layout */}
      <Text style={styles.subtitle}>Column (default)</Text>
      <View style={styles.column}>
        <Box label="A" />
        <Box label="B" />
        <Box label="C" />
      </View>

      {/* Space Between */}
      <Text style={styles.subtitle}>Space Between</Text>
      <View style={styles.spaceBetween}>
        <Box label="X" />
        <Box label="Y" />
        <Box label="Z" />
      </View>

      {/* Centered */}
      <Text style={styles.subtitle}>Centered</Text>
      <View style={styles.center}>
        <Box label="Center" />
      </View>

    </View>
  );
}


//components/Box.js
import React from "react";
import { View, Text } from "react-native";
import styles from "../styles/styles";

export default function Box({ label }) {
  return (
    <View style={styles.box}>
      <Text style={styles.boxText}>{label}</Text>
    </View>
  );
}

//styles/styles.js
import { StyleSheet } from "react-native";

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: "#f0f0f0",
  },

  title: {
    fontSize: 22,
    fontWeight: "bold",
    marginBottom: 10,
    textAlign: "center",
  },

  subtitle: {
    fontSize: 16,
    marginTop: 15,
    marginBottom: 5,
  },

  row: {
    flexDirection: "row",
  },

  column: {
    flexDirection: "column",
  },

  spaceBetween: {
    flexDirection: "row",
    justifyContent: "space-between",
  },

  center: {
    justifyContent: "center",
    alignItems: "center",
    height: 100,
  },

  box: {
    width: 60,
    height: 60,
    backgroundColor: "#4CAF50",
    margin: 5,
    justifyContent: "center",
    alignItems: "center",
  },

  boxText: {
    color: "#fff",
    fontWeight: "bold",
  },
});

export default styles;


