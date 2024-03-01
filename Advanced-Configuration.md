
# Advanced Configuration for streamlit-analytics2

`streamlit-analytics2` offers several advanced configuration options to give you more control over tracking and to enhance the functionality of your analytics. Here's how to utilize these features effectively:

## Custom Tracking

#### What
Custom tracking allows you to monitor specific events or interactions in your Streamlit app beyond the default page views and widget interactions.

## How
To implement custom tracking, you can use the `start_tracking()` and `stop_tracking()` methods around your custom event code:
```python
import streamlit as st
import streamlit_analytics2

streamlit_analytics2.start_tracking()
# Custom event tracking code here
streamlit_analytics2.stop_tracking()
```

### Why
Use custom tracking to gather insights on specific user actions that are crucial for your application's success, such as the completion of a form, interactions within a particular section of the app, or the usage frequency of a new feature.

## Password Protection

### What
This feature allows you to add a simple password layer to your analytics dashboard, helping to restrict access to sensitive analytics data.

### How
Enable password protection by specifying an `unsafe_password` when calling the `track()` method:
```python
streamlit_analytics2.track(unsafe_password="your_simple_password")
```
**Note**: This password is not encrypted, so choose something non-sensitive.

### Why
Password protection is essential if your analytics data contains sensitive information or if you want to limit access to your analytics dashboard to authorized personnel only.

## Firestore Integration

### What
Firestore integration enables you to store your analytics data in a Firestore database, providing a persistent and scalable solution for data storage.

### How
First, set up a Firestore database. Then, integrate it with `streamlit-analytics2` by providing the Firestore key file and collection name when starting tracking:
```python
streamlit_analytics2.track(firestore_key_file="path_to_your_firebase_key.json",
                            firestore_collection_name="your_collection_name")
```

### Why
Integrating Firestore is beneficial for long-term storage and analysis of analytics data. It's particularly useful for apps deployed over multiple sessions or requiring historical data analysis.

## JSON Storage

### What
JSON storage allows you to save your analytics results as a JSON file, offering a simple way to persist and later retrieve data.

### How
To save analytics data to a JSON file:
```python
streamlit_analytics2.track(save_to_json="path/to/file.json")
```
And to load existing data:
```python
streamlit_analytics2.track(load_from_json="path/to/file.json")
```

### Why
Storing data in a JSON file is a straightforward method for persisting analytics data without needing a database. It's suitable for smaller applications or for scenarios where data needs to be easily shared or analyzed offline.

## Conclusion

These advanced configuration options enhance the flexibility and functionality of `streamlit-analytics2`, allowing you to tailor the analytics to your application's specific needs. Whether you're looking to implement custom tracking, secure your data, persist data across sessions, or simplify your data storage solution, these features provide the tools you need to gain deeper insights into your Streamlit app's usage.
