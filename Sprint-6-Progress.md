# Sprint 6 – AI-Powered Travel Planner & Business Enhancements

## Sprint Goal

- Train a model to recommend and design travel plans using user data.
- Display and manage appointment bookings in both guide and business screens.
- Enable real-time fetch of user-created posts and events across the network.

---

## Sprint 6: In Progress Tasks

### TASK-022: Content-Based Travel Plan Recommendation System (Backend) – Incomplete

**Summary**  
Continued from Sprint 5. Focused on optimizing the content-based recommendation logic for generating travel plans tailored to individual user preferences and history.

**Acceptance Criteria**  
The system should generate structured travel itineraries using previously searched locations, saved events, and feedback history.

**Progress**

- Successfully implemented a content-based filtering system that suggests destinations based on each user’s previous activity.
- Optimized the recommendation logic to return relevant suggestions efficiently.
- We were able to personalize the travel recommendations for individual users.
- However, the next step—incorporating feedback from multiple users to further improve recommendation accuracy—is still pending and will be continued in Sprint 7.

---

### TASK-029: Local Business Appointments (Frontend & Backend) – In Progress

**Summary**  
UI and backend logic for businesses to manage user-booked appointments. Real-time sync and status updates are pending.

**Acceptance Criteria**  
Users and businesses can view and manage appointments. Data is consistently updated across both views.

**Progress**

- Backend logic for storing appointments is done.
- UI on business cards mostly implemented.

---

## Sprint 6: Completed Tasks

### TASK-027: Fetch Posts and Events to the Frontend (Frontend)

**Summary**  
Implemented real-time Firestore listeners to populate the main feed with user-generated content.

**Acceptance Criteria**  
Feed updates dynamically as new content is added.

**Code Snippet**

```ts
export const fetchPaginatedPosts = async (
  page: number = 1,
  pageSize: number = 10
): Promise<PostDisplay[]> => {
  try {
    const snapshot = await getDocs(collection(db, "user_posts"));

    let allPosts: PostDisplay[] = [];

    for (const postDoc of snapshot.docs) {
      const userId = postDoc.id;
      const postArray = postDoc.data().posts || [];
        //code

    // Sort by createdAt descending
    allPosts.sort(
      (a, b) =>
        new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime()
    );
    }}}
```

---

### TASK-028: User Booking Appointments

**Summary**  
Users can book appointments with local businesses. Bookings are saved in both the user’s and the business’s Firestore documents.

**Acceptance Criteria**  
Bookings appear in both user and business views, and can be edited or cancelled.

**Code Snippet**

```ts
export const saveAppointment = async (
  appointment: Appointment,
  businessId: string
) => {
  const user = auth.currentUser;
  if (!user) throw new Error("User not authenticated");

  // Add current user's UID to appointment only for business side
  const appointmentWithUID = {
    ...appointment,
    uid: user.uid,
  };
  console.log(appointmentWithUID);
  // Save to business document (appointments array)
  const businessRef = doc(db, "businesses", businessId);
  await updateDoc(businessRef, {
    appointments: arrayUnion(appointmentWithUID),
  });

  // Save original appointment (without UID) to global 'appointments' collection
  const globalAppointmentRef = doc(db, "appointments", appointment.bookingId);
  await setDoc(globalAppointmentRef, appointment);
};
```

---

### TASK-030: Testing & Debugging

**Summary**  
Debugged and tested real-time features. Fixed bugs in appointment booking logic and UI rendering.

**Acceptance Criteria**  
All new features work reliably under expected conditions.

---

## 🏆 Results for Sprint 5

<table>
  <tr>
    <td style="text-align: center;">
      <img src="https://github-production-user-asset-6210df.s3.amazonaws.com/84225899/437228854-166ff9ff-4a19-4246-914f-d8e89cc2c3c1.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250424%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250424T222749Z&X-Amz-Expires=300&X-Amz-Signature=19035bf978ed68d41132f5d4c094675d6bbce4a0417f14d1aaf0ea132695251e&X-Amz-SignedHeaders=host" width="200" alt="Feed Screen">
    </td>
    <td style="text-align: center;">
      <img src="https://github-production-user-asset-6210df.s3.amazonaws.com/84225899/437228855-284eb741-ca4e-4774-88c0-1e7c8204fbc5.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250424%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250424T222824Z&X-Amz-Expires=300&X-Amz-Signature=b46411bd3c4f062fc7370130b4163e0d323ff3d2ebc35277256ae71016eb2dd3&X-Amz-SignedHeaders=host" width="200" alt="Travel Guide Businesses">
    </td>
    <td style="text-align: center;">
      <img src="https://github-production-user-asset-6210df.s3.amazonaws.com/84225899/437228853-075dfd33-d403-452d-bbcd-5986fad81138.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250424%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250424T222843Z&X-Amz-Expires=300&X-Amz-Signature=29c64688aac6e371989ea53afe8795e9c97f8f03eb563b3faa0c4aa283f4d008&X-Amz-SignedHeaders=host" width="200" alt="Appointment booking">
    </td>
    <td style="text-align: center;">
      <img src="https://github-production-user-asset-6210df.s3.amazonaws.com/84225899/437228852-705c139c-a018-4789-90af-ff82c3aa3b47.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250424%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250424T222921Z&X-Amz-Expires=300&X-Amz-Signature=e07b797c40e9beb62647a233c6ce75eaea0b5477cf739719cb468e12b831da41&X-Amz-SignedHeaders=host" width="200" alt="Booked Appointments page">
    </td>
    
  </tr>
</table>

---
