# 🏁 Sprint 4 - User Session Enhancement & AI-Powered Recommendations

## 🎯 Sprint Goal

- Improve user session management for better authentication and session persistence.
- Develop and train a recommendation model for personalized event and place suggestions.
- Enhance user favorites functionality for both places and events.
- Improve the profile page with additional features and optimizations.

---

## Sprint 4: Completed Tasks

### TASK-017: Improve User Session Management (Frontend & Backend)

**Summary**:
Implement session persistence, better authentication handling, and performance optimizations.

**Acceptance Criteria**:
Users remain logged in unless they manually log out. No unnecessary session expirations.

**Code Snippet**:

```ts
// Session Persistence Implementation
const auth = getAuth();
onAuthStateChanged(auth, (user) => {
  if (user) {
    console.log("User is logged in:", user.email);
  } else {
    console.log("User is logged out");
  }
});
```

---

### TASK-018: Build & Train Recommendation Model (Backend) (In Progress)

**Summary**:
Develop an algorithm using machine learning techniques that works on content-based and user-feedback-based recommendations.

**Progress**:

- Currently training the model.
- Implemented an approach where event recommendations are based on user search history and favorite events.
- Search records are stored in dictionary format to track the highest searched cities by users.
- Fetching event data for these cities and finding similarities with user-saved favorites using cosine similarity.

**Code Snippet**:

```python
    # Convert events to DataFrame
    fetched_df = pd.DataFrame([event for event in fetched_events])
    favorite_df = pd.DataFrame([event for event in favorite_events])

    similarity_scores = cosine_similarity(favorite_features, all_features)
    scores = np.mean(similarity_scores, axis=0)

    return recommended_events
```

---

### TASK-019: Improve User Favorites for Places & Events (Frontend & Backend)

**Summary**:
Enhance the ability to save, update, and retrieve favorite places and events.

**Acceptance Criteria**:
Users can efficiently manage their favorites without data loss.

**Code Snippet**:

```ts
export const saveUserFavoritePlace = async (uid: string, place: any) => {
  const userRef = doc(db, "user_favorites", uid);
  try {
    await setDoc(
      userRef,
      {
        places: arrayUnion(place), // Save place object
        savedAt: serverTimestamp(),
      },
      { merge: true }
    );

  }
};

export const removeUserFavoritePlace = async (uid: string, placeId: string) => {

  try {
    const docSnap = await getDoc(userRef);

      await updateDoc(userRef, {
        places: updatedPlaces, // Save updated list without the removed place
      });

    }
  }
};
```

---

### TASK-020: Profile Page Enhancements (Frontend)

**Summary**:
Add more profile customization features and improve UI responsiveness.

**Acceptance Criteria**:
The profile page is more user-friendly.

**Code Snippet**:

```tsx
// logout
const handleLogout = async () => {
  try {
    await signOutUser();
    router.replace("/(auth)/login"); // Redirect to login screen
  } catch (error) {
    Alert.alert("Logout Failed", (error as any).message);
  }
};
//And more UI responsive and adding upload image option for the user.
```

---

### TASK-021: Testing & Debugging

**Summary**:
Conduct thorough testing of all new features and improvements.

**Acceptance Criteria**:
No major bugs, and all functionalities work smoothly.

---

## 🏆 Results for Sprint 4

<table>
  <tr>
    <td style="text-align: center;">
      <img src="https://github.com/user-attachments/assets/c7830d45-d4c6-4614-9166-966215af3656" width="200" alt="Fav Place">
    </td>
    <td style="text-align: center;">
      <img src="https://github-production-user-asset-6210df.s3.amazonaws.com/84225899/427298846-83cc0ddd-0482-4bfe-b138-2d6fa8986ab2.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250327%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250327T012241Z&X-Amz-Expires=300&X-Amz-Signature=c421ea0619e21e71106e942bf6429de3c012c4669ac7a83f614d315a46fae3ac&X-Amz-SignedHeaders=host" width="200" alt="Regular place">
    </td>
    <td style="text-align: center;">
      <img src="https://github.com/user-attachments/assets/7563a5ce-14d2-414c-8cbb-cbca89234f19" width="200" alt="Updated Recommendations">
    </td>
    <td style="text-align: center;">
      <img src="https://github.com/user-attachments/assets/bdf4b6f0-f06c-434c-8965-6b541e64cdce" width="200" alt="Profile Enhancements">
    </td>
  </tr>
</table>

---
