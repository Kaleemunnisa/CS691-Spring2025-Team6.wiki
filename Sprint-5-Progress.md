# 🏁 Sprint 5 – AI-Powered Travel Planner & Business Enhancements

## 🎯 Sprint Goal

- Train and implement an AI model to generate personalized travel plans.
- Enhance profile pages to support detailed business information.
- Introduce features for event posting, appointment booking, and local business interactions.
- Display relevant businesses to users based on location.

---

## ✅ Sprint 5: In Progress Tasks

### 🧠 TASK-022: Train AI Model for Travel Planning (Backend)

**Summary**:  
Developed and trained a machine learning model that generates structured travel itineraries using user preferences, history, and behavior data.

**Acceptance Criteria**:  
The model successfully suggests the next trip he can visit.

**Progress**:

- We have maintaining user profiles so we were not likely to use a dummy data so we have moved to next sprint.

## ✅ Sprint 5: Completed Tasks

### 👤 TASK-023: Profile Page Business Enhancements (Frontend)

**Summary**:  
Updated the profile interface for businesses to include fields such as services offered, business location, and availability.

**Acceptance Criteria**:  
Users can input, edit, and persist detailed business-related information.

**Code Snippet**:

```tsx
// Business Services Input
{
  currentUserData.userType === "business" && (
    <BusinessImagesUpdateSection
      setBusinessImages={setBusinessImages}
      businessImages={businessImages}
    />
  );
}

// Location & Map Pin Drop handled using Expo Location API
```

---

### 📅 TASK-024: User Event Posting (Frontend & Backend)

**Summary**:  
Enabled users to post public events, and manage those interactions.

**Acceptance Criteria**:  
Users can seamlessly create, edit, and delete their events.

**Code Snippet**:

```ts
// Post
export const saveUserCreatedPost = async (
  postData: Omit<Post, "id">
): Promise<Post> => {
  const user = auth.currentUser;
  if (!user) throw new Error("No user is currently authenticated.");
  const userId = user.uid;
  const uidSuffix = userId.slice(-5);
  const userPostsRef = doc(db, "user_posts", userId);
  //logic
  await setDoc(
    userPostsRef,
    {
      posts: arrayUnion(fullPost),
      updatedAt: serverTimestamp(),
    },
    { merge: true }
  );

  return fullPost;
};

// Create Event
export const saveUserCreatedEvent = async (
  eventData: Omit<Event, "id">
): Promise<Event> => {
  const user = auth.currentUser;
  if (!user) throw new Error("No user is currently authenticated.");
  const userId = user.uid;
  const uidSuffix = userId.slice(-5);
  const userEventsRef = doc(db, "user_created_events", userId);
  //logic
  return fullEvent;
};
```

---

### 🏪 TASK-025: Local Business Listings (Frontend & Backend)

**Summary**:  
Implemented dynamic display of nearby businesses based on user location. Integrated map markers and detail views.

**Acceptance Criteria**:  
Relevant business cards appear for users to interact with, filtered by current GPS location.

**Code Snippet**:

```ts

 {userType === "business" && (
              <>
                <Text style={styles.label}>Business Type:</Text>
                <Picker
                  selectedValue={businessData.businessType}
                  onValueChange={(value) => handleChange("businessType", value)}
                  style={styles.picker}
                  itemStyle={styles.pickerItem}
                >

                  <Picker.Item
                    label="Restaurant"
                    value="restaurant"
                    color={textColor}
                  />
                  <Picker.Item
                    label="Cafe & Bakery"
                    value="cafe"
                    color={textColor}
                  />

                  //Other properties
             </>
)}
```

---

### 🧪 TASK-026: Testing & Debugging

**Summary**:  
Thorough testing of the new AI features, UI enhancements, and backend functions.

**Acceptance Criteria**:  
All features passed test scenarios with no major bugs found.

---

## 🏆 Results for Sprint 5

<table>
  <tr>
    <td style="text-align: center;">
      <img src="https://github-production-user-asset-6210df.s3.amazonaws.com/84225899/433142036-c7f2055d-9b97-4deb-976b-19c39aa3276b.PNG?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250413%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250413T145211Z&X-Amz-Expires=300&X-Amz-Signature=db056b66636eac4a4cc705a817e1adddfbbe259467257007c696e0cbadfb27c4&X-Amz-SignedHeaders=host" width="200" alt="Business Registeration">
    </td>
    <td style="text-align: center;">
      <img src="https://github-production-user-asset-6210df.s3.amazonaws.com/84225899/433142034-3077eea8-01e4-48ce-8bc1-dc9b07396a63.PNG?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250413%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250413T145239Z&X-Amz-Expires=300&X-Amz-Signature=441e726157f296fe7936a445045e8a085a398091ee17c03d851a633ec19b28ac&X-Amz-SignedHeaders=host" width="200" alt="Share Post To Feed">
    </td>
    <td style="text-align: center;">
      <img src="https://github-production-user-asset-6210df.s3.amazonaws.com/84225899/433142035-d81283bb-f6dd-4dfd-947f-d4da0ac723b6.PNG?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250413%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250413T145303Z&X-Amz-Expires=300&X-Amz-Signature=6839c95ac9c381cd4fd5326a6e5492b84fa8151ab1451c91fd3bbeabe9b625e5&X-Amz-SignedHeaders=host" width="200" alt="Share Event To feed">
    </td>
    
  </tr>
</table>
