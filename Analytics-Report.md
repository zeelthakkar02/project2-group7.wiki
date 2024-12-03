# **Travel App - Analytics Report**

## Overview of Analytics:

In this section, we provide an analysis of the app’s performance based on the data collected from user interactions and API usage. 

### Key Metrics:
- **Number of active users**: Track how many users are logging in to the app regularly.
- **API Usage**: Metrics related to how often the Google Vision API is used (number of image recognition requests).
- **User Feedback**: Insights based on user feedback for app performance and suggestions for improvement.

### Performance Summary:
- The app processed a total of **500 images** during the last month with **95% accuracy** in image recognition using the Google Vision API.
- **User Signups** increased by **20%** over the last month due to the introduction of social media login options.
  
### Challenges Faced:
- **API Rate Limits**: We encountered rate limits with Google Vision API when there were large spikes in traffic. This led to slower image processing during peak usage times.
- **Database Optimization**: Firestore queries were slow with high volumes of data. We resolved this by adding indexing to certain fields.

### Recommendations:
- Implement **caching** for frequently queried data to reduce database load.
- Optimize the image processing pipeline to handle high volumes efficiently.

**Download PDF Report**:  
[Analytics Report PDF](#)  
*(Replace with actual link to your PDF if available)*
