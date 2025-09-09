# Firebase Cheat Sheet

## Quick Reference

Firebase is Google's mobile and web application development platform that provides backend services like authentication, real-time database, cloud storage, hosting, and analytics.

### Setup and Installation

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Initialize Firebase project
firebase init

# Deploy to Firebase
firebase deploy

# Install Firebase SDK (Web)
npm install firebase

# Install Firebase SDK (React Native)
npm install @react-native-firebase/app

# Install Firebase SDK (Flutter)
flutter pub add firebase_core
```

## Core Services

### Authentication

```javascript
// Web/React Native
import { getAuth, signInWithEmailAndPassword, createUserWithEmailAndPassword, signOut } from 'firebase/auth';

const auth = getAuth();

// Sign up
const signUp = async (email, password) => {
  try {
    const userCredential = await createUserWithEmailAndPassword(auth, email, password);
    const user = userCredential.user;
    console.log('User created:', user.uid);
  } catch (error) {
    console.error('Sign up error:', error.message);
  }
};

// Sign in
const signIn = async (email, password) => {
  try {
    const userCredential = await signInWithEmailAndPassword(auth, email, password);
    const user = userCredential.user;
    console.log('User signed in:', user.uid);
  } catch (error) {
    console.error('Sign in error:', error.message);
  }
};

// Sign out
const logout = async () => {
  try {
    await signOut(auth);
    console.log('User signed out');
  } catch (error) {
    console.error('Sign out error:', error.message);
  }
};

// Auth state observer
import { onAuthStateChanged } from 'firebase/auth';

onAuthStateChanged(auth, (user) => {
  if (user) {
    console.log('User is signed in:', user.uid);
  } else {
    console.log('User is signed out');
  }
});

// Google Sign In
import { GoogleAuthProvider, signInWithPopup } from 'firebase/auth';

const signInWithGoogle = async () => {
  const provider = new GoogleAuthProvider();
  try {
    const result = await signInWithPopup(auth, provider);
    const user = result.user;
    console.log('Google sign in successful:', user.uid);
  } catch (error) {
    console.error('Google sign in error:', error.message);
  }
};
```

```dart
// Flutter
import 'package:firebase_auth/firebase_auth.dart';

class AuthService {
  final FirebaseAuth _auth = FirebaseAuth.instance;

  // Current user stream
  Stream<User?> get user => _auth.authStateChanges();

  // Sign up
  Future<User?> signUp(String email, String password) async {
    try {
      UserCredential result = await _auth.createUserWithEmailAndPassword(
        email: email, 
        password: password
      );
      return result.user;
    } catch (e) {
      print('Sign up error: $e');
      return null;
    }
  }

  // Sign in
  Future<User?> signIn(String email, String password) async {
    try {
      UserCredential result = await _auth.signInWithEmailAndPassword(
        email: email, 
        password: password
      );
      return result.user;
    } catch (e) {
      print('Sign in error: $e');
      return null;
    }
  }

  // Sign out
  Future<void> signOut() async {
    await _auth.signOut();
  }
}
```

### Firestore Database

```javascript
// Web/React Native
import { getFirestore, collection, addDoc, getDocs, doc, updateDoc, deleteDoc, onSnapshot, query, where, orderBy } from 'firebase/firestore';

const db = getFirestore();

// Add document
const addUser = async (userData) => {
  try {
    const docRef = await addDoc(collection(db, 'users'), userData);
    console.log('Document written with ID: ', docRef.id);
  } catch (error) {
    console.error('Error adding document: ', error);
  }
};

// Get all documents
const getUsers = async () => {
  try {
    const querySnapshot = await getDocs(collection(db, 'users'));
    const users = [];
    querySnapshot.forEach((doc) => {
      users.push({ id: doc.id, ...doc.data() });
    });
    return users;
  } catch (error) {
    console.error('Error getting documents: ', error);
  }
};

// Real-time listener
const listenToUsers = (callback) => {
  const unsubscribe = onSnapshot(collection(db, 'users'), (querySnapshot) => {
    const users = [];
    querySnapshot.forEach((doc) => {
      users.push({ id: doc.id, ...doc.data() });
    });
    callback(users);
  });
  
  return unsubscribe; // Call this function to stop listening
};

// Update document
const updateUser = async (userId, userData) => {
  try {
    const userRef = doc(db, 'users', userId);
    await updateDoc(userRef, userData);
    console.log('Document updated');
  } catch (error) {
    console.error('Error updating document: ', error);
  }
};

// Delete document
const deleteUser = async (userId) => {
  try {
    await deleteDoc(doc(db, 'users', userId));
    console.log('Document deleted');
  } catch (error) {
    console.error('Error deleting document: ', error);
  }
};

// Queries
const getActiveUsers = async () => {
  const q = query(
    collection(db, 'users'),
    where('isActive', '==', true),
    orderBy('createdAt', 'desc')
  );
  
  const querySnapshot = await getDocs(q);
  const users = [];
  querySnapshot.forEach((doc) => {
    users.push({ id: doc.id, ...doc.data() });
  });
  return users;
};

// Subcollections
const addUserPost = async (userId, postData) => {
  try {
    const docRef = await addDoc(collection(db, 'users', userId, 'posts'), postData);
    console.log('Post added with ID: ', docRef.id);
  } catch (error) {
    console.error('Error adding post: ', error);
  }
};
```

```dart
// Flutter
import 'package:cloud_firestore/cloud_firestore.dart';

class FirestoreService {
  final FirebaseFirestore _db = FirebaseFirestore.instance;

  // Add document
  Future<String> addUser(Map<String, dynamic> userData) async {
    try {
      DocumentReference docRef = await _db.collection('users').add(userData);
      return docRef.id;
    } catch (e) {
      print('Error adding user: $e');
      rethrow;
    }
  }

  // Get documents
  Future<List<Map<String, dynamic>>> getUsers() async {
    try {
      QuerySnapshot querySnapshot = await _db.collection('users').get();
      return querySnapshot.docs.map((doc) => {
        'id': doc.id,
        ...doc.data() as Map<String, dynamic>
      }).toList();
    } catch (e) {
      print('Error getting users: $e');
      return [];
    }
  }

  // Stream documents
  Stream<List<Map<String, dynamic>>> usersStream() {
    return _db.collection('users').snapshots().map((snapshot) =>
        snapshot.docs.map((doc) => {
          'id': doc.id,
          ...doc.data() as Map<String, dynamic>
        }).toList());
  }

  // Update document
  Future<void> updateUser(String userId, Map<String, dynamic> userData) async {
    try {
      await _db.collection('users').doc(userId).update(userData);
    } catch (e) {
      print('Error updating user: $e');
      rethrow;
    }
  }

  // Delete document
  Future<void> deleteUser(String userId) async {
    try {
      await _db.collection('users').doc(userId).delete();
    } catch (e) {
      print('Error deleting user: $e');
      rethrow;
    }
  }
}
```

### Cloud Storage

```javascript
// Web/React Native
import { getStorage, ref, uploadBytes, getDownloadURL, deleteObject } from 'firebase/storage';

const storage = getStorage();

// Upload file
const uploadFile = async (file, path) => {
  try {
    const storageRef = ref(storage, path);
    const snapshot = await uploadBytes(storageRef, file);
    const downloadURL = await getDownloadURL(snapshot.ref);
    console.log('File uploaded successfully:', downloadURL);
    return downloadURL;
  } catch (error) {
    console.error('Upload error:', error);
  }
};

// Upload with progress
import { uploadBytesResumable } from 'firebase/storage';

const uploadWithProgress = (file, path, onProgress) => {
  const storageRef = ref(storage, path);
  const uploadTask = uploadBytesResumable(storageRef, file);

  uploadTask.on('state_changed',
    (snapshot) => {
      const progress = (snapshot.bytesTransferred / snapshot.totalBytes) * 100;
      onProgress(progress);
    },
    (error) => {
      console.error('Upload error:', error);
    },
    async () => {
      const downloadURL = await getDownloadURL(uploadTask.snapshot.ref);
      console.log('File available at:', downloadURL);
    }
  );
  
  return uploadTask;
};

// Delete file
const deleteFile = async (path) => {
  try {
    const storageRef = ref(storage, path);
    await deleteObject(storageRef);
    console.log('File deleted successfully');
  } catch (error) {
    console.error('Delete error:', error);
  }
};
```

### Cloud Functions

```javascript
// functions/index.js
const functions = require('firebase-functions');
const admin = require('firebase-admin');
admin.initializeApp();

// HTTP Cloud Function
exports.helloWorld = functions.https.onRequest((request, response) => {
  response.send("Hello from Firebase!");
});

// Firestore Trigger
exports.onUserCreate = functions.firestore
  .document('users/{userId}')
  .onCreate((snap, context) => {
    const userData = snap.data();
    const userId = context.params.userId;
    
    console.log('New user created:', userId, userData);
    
    // Send welcome email, create user profile, etc.
    return null;
  });

// Authentication Trigger
exports.onUserSignUp = functions.auth.user().onCreate((user) => {
  const customClaims = {
    role: 'user',
    createdAt: new Date().toISOString()
  };
  
  return admin.auth().setCustomUserClaims(user.uid, customClaims);
});

// Scheduled Function
exports.dailyCleanup = functions.pubsub
  .schedule('every day 02:00')
  .timeZone('America/New_York')
  .onRun((context) => {
    console.log('Running daily cleanup');
    // Cleanup old data, send reports, etc.
    return null;
  });

// Callable Function
exports.addAdminRole = functions.https.onCall((data, context) => {
  // Check authentication
  if (!context.auth) {
    throw new functions.https.HttpsError('failed-precondition', 'Must be authenticated');
  }
  
  // Add custom claims
  return admin.auth().setCustomUserClaims(data.uid, { admin: true });
});
```

### Analytics

```javascript
// Web
import { getAnalytics, logEvent } from 'firebase/analytics';

const analytics = getAnalytics();

// Log events
logEvent(analytics, 'select_content', {
  content_type: 'image',
  content_id: 'P12453'
});

logEvent(analytics, 'purchase', {
  currency: 'USD',
  value: 15.25,
  transaction_id: 'T12345'
});

// Set user properties
import { setUserProperties } from 'firebase/analytics';

setUserProperties(analytics, {
  favorite_food: 'apples',
  favorite_color: 'blue'
});
```

```dart
// Flutter
import 'package:firebase_analytics/firebase_analytics.dart';

class AnalyticsService {
  static FirebaseAnalytics analytics = FirebaseAnalytics.instance;
  static FirebaseAnalyticsObserver observer = FirebaseAnalyticsObserver(analytics: analytics);

  static Future<void> logSelectContent(String contentType, String itemId) async {
    await analytics.logSelectContent(
      contentType: contentType,
      itemId: itemId,
    );
  }

  static Future<void> logPurchase(double value, String currency) async {
    await analytics.logPurchase(
      value: value,
      currency: currency,
    );
  }

  static Future<void> setUserProperty(String name, String value) async {
    await analytics.setUserProperty(name: name, value: value);
  }
}
```

### Cloud Messaging (Push Notifications)

```javascript
// Web
import { getMessaging, getToken, onMessage } from 'firebase/messaging';

const messaging = getMessaging();

// Get FCM token
const getFCMToken = async () => {
  try {
    const token = await getToken(messaging, {
      vapidKey: 'YOUR_VAPID_KEY'
    });
    console.log('FCM Token:', token);
    return token;
  } catch (error) {
    console.error('Error getting FCM token:', error);
  }
};

// Listen for foreground messages
onMessage(messaging, (payload) => {
  console.log('Message received:', payload);
  // Handle the message
});

// Send notification from backend
const sendNotification = async (token, title, body) => {
  const message = {
    notification: {
      title: title,
      body: body,
    },
    token: token,
  };

  try {
    const response = await admin.messaging().send(message);
    console.log('Successfully sent message:', response);
  } catch (error) {
    console.error('Error sending message:', error);
  }
};
```

```dart
// Flutter
import 'package:firebase_messaging/firebase_messaging.dart';

class MessagingService {
  static final FirebaseMessaging _messaging = FirebaseMessaging.instance;

  static Future<void> initialize() async {
    // Request permission
    NotificationSettings settings = await _messaging.requestPermission(
      alert: true,
      badge: true,
      sound: true,
    );

    if (settings.authorizationStatus == AuthorizationStatus.authorized) {
      print('User granted permission');
    }

    // Get FCM token
    String? token = await _messaging.getToken();
    print('FCM Token: $token');

    // Listen for foreground messages
    FirebaseMessaging.onMessage.listen((RemoteMessage message) {
      print('Received message: ${message.notification?.title}');
      // Show local notification
    });

    // Handle background messages
    FirebaseMessaging.onBackgroundMessage(_firebaseMessagingBackgroundHandler);
  }

  static Future<void> subscribeToTopic(String topic) async {
    await _messaging.subscribeToTopic(topic);
  }

  static Future<void> unsubscribeFromTopic(String topic) async {
    await _messaging.unsubscribeFromTopic(topic);
  }
}

// Background message handler
Future<void> _firebaseMessagingBackgroundHandler(RemoteMessage message) async {
  print('Handling background message: ${message.messageId}');
}
```

## Security Rules

### Firestore Rules

```javascript
// firestore.rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Public read, authenticated write
    match /posts/{document} {
      allow read: if true;
      allow write: if request.auth != null;
    }
    
    // User can only access their own data
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Admin only access
    match /admin/{document} {
      allow read, write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    
    // Complex validation
    match /products/{productId} {
      allow create: if request.auth != null &&
        request.resource.data.keys().hasAll(['name', 'price', 'category']) &&
        request.resource.data.price is number &&
        request.resource.data.price > 0;
        
      allow update: if request.auth != null &&
        resource.data.author == request.auth.uid;
        
      allow delete: if request.auth != null &&
        (resource.data.author == request.auth.uid || 
         get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin');
    }
  }
}
```

### Storage Rules

```javascript
// storage.rules
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    // User can only upload to their own folder
    match /users/{userId}/{allPaths=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Public images, authenticated upload
    match /public/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null &&
        request.resource.size < 5 * 1024 * 1024 && // 5MB limit
        request.resource.contentType.matches('image/.*');
    }
    
    // Profile pictures with validation
    match /profiles/{userId}/avatar.jpg {
      allow read: if true;
      allow write: if request.auth != null &&
        request.auth.uid == userId &&
        request.resource.size < 2 * 1024 * 1024 && // 2MB limit
        request.resource.contentType == 'image/jpeg';
    }
  }
}
```

## Common Patterns

### CRUD Operations Helper

```javascript
// firestore-helper.js
class FirestoreHelper {
  constructor(collectionName) {
    this.collection = collection(getFirestore(), collectionName);
  }

  async create(data) {
    const docData = {
      ...data,
      createdAt: new Date(),
      updatedAt: new Date()
    };
    const docRef = await addDoc(this.collection, docData);
    return { id: docRef.id, ...docData };
  }

  async getAll() {
    const snapshot = await getDocs(this.collection);
    return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
  }

  async getById(id) {
    const docRef = doc(getFirestore(), this.collection.path, id);
    const docSnap = await getDoc(docRef);
    return docSnap.exists() ? { id: docSnap.id, ...docSnap.data() } : null;
  }

  async update(id, data) {
    const docRef = doc(getFirestore(), this.collection.path, id);
    const updateData = {
      ...data,
      updatedAt: new Date()
    };
    await updateDoc(docRef, updateData);
    return { id, ...updateData };
  }

  async delete(id) {
    const docRef = doc(getFirestore(), this.collection.path, id);
    await deleteDoc(docRef);
  }

  subscribe(callback) {
    return onSnapshot(this.collection, (snapshot) => {
      const items = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      callback(items);
    });
  }
}

// Usage
const usersHelper = new FirestoreHelper('users');

// Create user
const newUser = await usersHelper.create({ name: 'John', email: 'john@example.com' });

// Get all users
const users = await usersHelper.getAll();

// Subscribe to changes
const unsubscribe = usersHelper.subscribe((users) => {
  console.log('Users updated:', users);
});
```

### Authentication Hook (React)

```javascript
// useAuth.js
import { useState, useEffect, createContext, useContext } from 'react';
import { getAuth, onAuthStateChanged } from 'firebase/auth';

const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const auth = getAuth();
    const unsubscribe = onAuthStateChanged(auth, (user) => {
      setUser(user);
      setLoading(false);
    });

    return unsubscribe;
  }, []);

  const value = {
    user,
    loading
  };

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
};

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
};
```

## Performance Optimization

### Firestore Best Practices

```javascript
// Use pagination for large datasets
const getPaginatedUsers = async (lastDoc = null, limit = 10) => {
  let q = query(
    collection(db, 'users'),
    orderBy('createdAt', 'desc'),
    limitQuery(limit)
  );

  if (lastDoc) {
    q = query(q, startAfter(lastDoc));
  }

  const snapshot = await getDocs(q);
  const users = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
  const lastVisible = snapshot.docs[snapshot.docs.length - 1];

  return { users, lastVisible };
};

// Use indexes for complex queries
const getFilteredUsers = async (status, category) => {
  // Make sure to create composite index in Firebase Console
  const q = query(
    collection(db, 'users'),
    where('status', '==', status),
    where('category', '==', category),
    orderBy('createdAt', 'desc')
  );

  const snapshot = await getDocs(q);
  return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
};

// Batch operations for multiple writes
import { writeBatch } from 'firebase/firestore';

const batchUpdate = async (updates) => {
  const batch = writeBatch(db);

  updates.forEach(({ docId, data }) => {
    const docRef = doc(db, 'users', docId);
    batch.update(docRef, data);
  });

  await batch.commit();
};
```

## Official Resources

- [Firebase Documentation](https://firebase.google.com/docs)
- [Firebase Console](https://console.firebase.google.com/)
- [Firebase CLI Reference](https://firebase.google.com/docs/cli)
- [Firebase SDKs](https://firebase.google.com/docs/web/setup)
- [Firebase Samples](https://github.com/firebase/snippets-web)
- [Firebase YouTube Channel](https://www.youtube.com/c/Firebase)
- [Firebase Blog](https://firebase.blog/)

## Community and Tools

- [Firebase Community](https://firebase.google.com/community)
- [Firebase Stack Overflow](https://stackoverflow.com/questions/tagged/firebase)
- [Firebase Discord](https://discord.gg/BN2cgc3)
- [Awesome Firebase](https://github.com/jthegedus/awesome-firebase)
- [FirebaseExtended](https://github.com/FirebaseExtended)
- [FlutterFire](https://firebase.flutter.dev/)
- [AngularFire](https://github.com/angular/angularfire)