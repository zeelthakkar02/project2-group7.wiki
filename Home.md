Done By-
Group 7

Saksham Jain- dn5003

Zeel thakker- en7825

Aryan - dc9128



# *Project Proposal: Image-based Travel Recommendation System*

## *Purpose of the Application*
The Image-based Travel Recommendation System is designed to help users discover personalized travel destinations by uploading images from their past travel experiences. The application analyzes the uploaded images using the **Google Vision API** and recommends travel destinations based on the objects, scenes, and landmarks detected in the images. 

---

## *Overview of the Interface*

### *1. User Input (Image Upload)*
- **Functionality**: Users upload images from their previous travels to the system.
- **Interface Mockup**: A simple upload button or drag-and-drop area allows users to submit images. There will be clear instructions about the file formats (JPEG, PNG, etc.).

#### *Example UI (Mockup)*:
- A large image upload area with a button labeled "Upload Image" or "Get Travel Suggestions" after uploading.

![Image Upload Mockup](https://github.com/user-attachments/assets/e9265e3e-318b-4035-bbcb-995ba4b1f681)

### *2. Image Analysis and Data Generation*
- **Process**: Once an image is uploaded, the **Google Vision API** analyzes the visual content of the image, identifying objects, landmarks, and scenes.
- **Data Flow**: The identified labels (such as landmarks, activities, etc.) are then linked to corresponding travel destinations via the **Google Places API**.
- **Backend Storage**: The results are stored in a database, associated with the user’s profile.

### *3. Travel Recommendations (Generated Output)*
- **Functionality**: Based on the image analysis, the system generates personalized travel recommendations.
- **Interface Mockup**:
  - A section displays the recommended destinations with their name, address, rating, and a "Save" button for storing them in the user profile.

#### *Example UI (Mockup)*:
- A list of travel destinations with:
  - Name of the destination.
  - Address and rating.
  - Option to view more details or save the destination.

### *4. Storage and Retrieval of Data*
- **Data Storage**: The analysis results (image labels) and travel recommendations are stored in a database linked to each user's profile.
- **Retrieval**: Users can view past recommendations and saved destinations when they log in again.

![UML Diagram](https://github.com/user-attachments/assets/ab4f3c43-83ec-4b17-abc9-10dc49149e21)

---

## *Database Structure (Backend)*

### *1. Users*
- Stores user information (user ID, name, etc.).

### *2. Image Analysis Results*
- Stores labels returned by Google Vision API for each uploaded image.

### *3. Travel Recommendations*
- Stores suggested travel destinations for each image, including destination details like name, address, and rating.

### *4. Saved Destinations*
- Stores user-selected destinations for future reference.

### *Data Flow*:
1. User uploads an image → Google Vision API analyzes it.
2. Image labels are stored in the *Image Analysis Results* table.
3. Travel destinations are fetched via Google Places API and stored in the *Travel Recommendations* table.
4. Users can save destinations, and the data is saved in the *Saved Destinations* table linked to their profile.

---

## *Conclusion*
This application simplifies the travel recommendation process by allowing users to upload images from their travel experiences. The system uses advanced image analysis and Google APIs to suggest personalized travel destinations, offering a seamless and interactive experience for users to explore new places based on their past journeys.
