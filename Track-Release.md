# Track Release Page Documentation

The **Track Release Page** allows users to create, edit, and view track releases on your platform. This page includes uploading cover images and audio files, selecting interplanetary players and sound engines, and filling in track-specific details.

---

## Table of Contents

1. [Purpose](#purpose)
2. [Setup](#setup)
3. [File Structure](#file-structure)
4. [Functionality](#functionality)
5. [Key Features](#key-features)
6. [Common Tasks](#common-tasks)
7. [Event Handling and JavaScript Logic](#event-handling-and-javascript-logic)
8. [Troubleshooting](#troubleshooting)
9. [Future Improvements](#future-improvements)

---

### 1. Purpose

The **Track Release Page** is designed to allow users to manage their tracks with the following key features:
- **Create new track releases**
- **Edit existing tracks**
- **View track details**

The page supports detailed track metadata and media uploads, including cover images and audio files.

---

### 2. Setup

To set up and integrate the Track Release Page, ensure you have the following:

- **API**: Requires endpoints for fetching interplanetary players, sound engines, and track details.
- **Authentication**: The page retrieves the `userId` from `localStorage` to verify user ownership.
- **File Storage**: Cover images and audio files are uploaded via presigned URLs. Ensure the backend has a mechanism for generating these URLs.
- **JavaScript Framework**: While vanilla JavaScript is used, consider using a front-end framework (React, Vue) if you plan to scale the project.

**Prerequisites**:
- Node.js and npm
- Backend server supporting file uploads and API requests

---

### 3. File Structure

Below is a breakdown of the main components in the `track-release.html` file:

- **YAML Front Matter**: Specifies layout, page title, and localization keys.
  
- **HTML Structure**:
  - **Form Container**: Houses the form elements.
  - **Button Container**: Contains navigation and action buttons.
  - **Form Fields**: For track details, media uploads, and interplanetary player selection.
  - **JavaScript Code**: Initializes the form, fetches data, and handles form submission and validation.

### 4. Functionality

The page operates in three main modes: **Create**, **Edit**, and **View**.

- **Create Mode**: The user enters track details and uploads files for a new release.
- **Edit Mode**: The user modifies details of an existing track.
- **View Mode**: Displays the track's information without editing capabilities.
  
#### Form Structure

The form fields cover all essential metadata, including:
- Track name, description, genre, mood, release date, and artists
- Selection for interplanetary players and sound engines
- File uploads for cover image and audio files

#### Fetching Data
The `initializeForm` function fetches:
- **Player and Sound Engine Data**: Retrieved from `API_BASE_URL` endpoints and populated into dropdowns.
- **Track Details**: For edit/view modes, track details are fetched by `trackId` and populated in the form.

---

### 5. Key Features

- **Dynamic Form Modes**: The form toggles between view, edit, and create modes based on URL parameters.
- **File Uploads**: Uses presigned URLs to securely upload cover images and audio files.
- **Toast Notifications**: Feedback for errors, success, and form validation.
- **Interactive Elements**:
  - **Collapsible Sections**: Expandable section for optional fields.
  - **Artist Field Management**: Dynamic addition and removal of artist fields.
- **Error Handling and Loading States**: Provides user feedback during data fetching, submission, and file uploads.

---

### 6. Common Tasks

#### Adding a New Track
1. Navigate to `/voyage/track-release?mode=create`.
2. Fill out the required fields (track name, artists, etc.).
3. Upload a cover image and an audio file.
4. Submit the form to save the new track.

#### Editing a Track
1. Navigate to `/voyage/track-release?mode=edit&trackId=<TRACK_ID>`.
2. Modify the fields as needed.
3. Submit the form to save changes.

#### Viewing Track Details
1. Navigate to `/voyage/track-release?mode=view&trackId=<TRACK_ID>`.
2. Track details will be displayed in a non-editable format.

#### Managing Artists
- **Add Another Artist**: Click the "Add Another Artist" button.
- **Remove an Artist**: Click the "Remove" button next to the artist entry.

---

### 7. Event Handling and JavaScript Logic

The JavaScript file provides the core functionality for dynamic interactions:

#### Main Functions

- **initializeForm()**: Initializes the form, sets mode, and fetches player and engine data.
- **fetchPlayersData() / fetchSoundEnginesData()**: Fetch data for players and sound engines, populating dropdowns.
- **populatePlayerDropdown() / populateSoundEngineDropdown()**: Populates dropdowns based on API responses.
- **loadTrackDetails()**: Fetches and displays track details when editing or viewing a track.
- **setFormMode()**: Adjusts the page view based on the current mode (`create`, `edit`, or `view`).

#### File Upload

- **uploadFilesAndFinalize(trackId)**: Handles file uploads after metadata submission. Files are uploaded to a server using presigned URLs generated by backend API calls.

#### Form Validation

- **handleFormSubmit()**: Validates form data, checks required fields, confirms file size limits, and displays error messages if necessary.

---

### 8. Troubleshooting

#### Issue: File Upload Failure
- **Solution**: Check the backend presigned URL generation endpoint. Confirm the server settings for maximum file size and file type restrictions.

#### Issue: Track Details Not Loading
- **Solution**: Ensure the track ID is passed correctly in the URL. Verify that the backend API returns the correct track details.

#### Issue: Form Stuck in Loading State
- **Solution**: Check the console for JavaScript errors. Verify that all asynchronous operations complete successfully.

#### Issue: Page Does Not Switch Modes Correctly
- **Solution**: Check the URL parameters. Ensure that `mode` and `trackId` are set accurately. Confirm that `setFormMode` is called correctly.

#### Issue: Toasts Not Displaying
- **Solution**: Ensure the `toastContainer` is present in the DOM. Check the `showToast` function for errors.

---

### 9. Future Improvements

1. **Modularization**: Consider modularizing the JavaScript code by separating form logic, API handling, and event listeners.
2. **Real-Time Validation**: Add real-time validation for file sizes and input fields.
3. **Error Logging**: Integrate a service like Sentry for tracking JavaScript errors in production.
4. **Accessibility**: Ensure keyboard navigation and screen reader compatibility for all interactive elements.
5. **User Experience**: Add loading indicators for API calls and smoother transitions between form modes.

---

This document serves as a guide to understanding, maintaining, and troubleshooting the **Track Release Page**. For questions or updates, feel free to edit this wiki or reach out to the development team.