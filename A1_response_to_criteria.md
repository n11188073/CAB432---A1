Assignment 1 - REST API Project - Response to Criteria
================================================

Overview
------------------------------------------------

- **Name: Bernardine Choi**
- **Student number: n11188073**
- **Application name: Filter.Img**
- **Two line description: Filter.Img is a Node.js REST API that lets users securely upload, process and download images. It supports per-user authentication with JWT and offers basic filters like thumbnail, invert, and sepia.** 


Core criteria
------------------------------------------------

### Containerise the app

- **ECR Repository name: n11188073_a1**
- **Video timestamp: 0:00:48**
- **Relevant files:**
    - **Dockerfile**
    - **package.json**
    - **index.js**

### Deploy the container

- **EC2 instance ID: i-05e1da2a7e06724b3 (n11188073-A1)**
- **Video timestamp: 0:00:39**

### User login

- **One line description: Users can log in with JWT authentication**
- **Video timestamp: 0:01:32 on Hoppscotch or 0:03:07 on app**
- **Relevant files:**
    - **routes/auth.js**
    - **index.js**

### REST API

- **One line description: Using REST endpoints to upload, process, and list images**
- **Video timestamp: 0:01:39**
- **Relevant files:**
    - **routes/upload.js**
    - **routes/process.js**
    - **routes/images.js**
    - **index.js**

### Data types

- **One line description: The app stores uploaded and processed images**
- **Video timestamp: 0:02:52 on Hoppscotch, 0:03:11 on app or 0:04:27 in files**
- **Relevant files:**
    - **routes/upload.js**
    - **routes/process.js**

#### First kind

- **One line description: Uploaded images**
- **Type: File (jpg, jpeg, png)**
- **Rationale: Main asset to upload and store data**
- **Video timestamp: 0:01:39 on Hoppscotch or 0:03:12 on app**
- **Relevant files:**
    - **routes/upload.js**

#### Second kind

- **One line description: Processed images**
- **Type: JSON object stored in memory**
- **Rationale: Tracks owner, filename, applied filter, and timestamp of each processed image**
- **Video timestamp: 0:02:21 on Hoppscotch or 0:03:20 on app**
- **Relevant files:**
  - **routes/process.js**

### CPU intensive task

 **One line description: Processing images by utilising sharp to apply transformations of invert, sepia or thumbnail images**
- **Video timestamp: 0:02:21 on Hoppscotch or 0:03:20 on app** 
- **Relevant files:**
    - **routes/process.js**
    - **Hoppscotch**

### CPU load testing

 **One line description: Requesting multiple requests to /process/:filename to apply filters repeatedly**
- **Video timestamp: 0:03:37 using htop command** 
- **Relevant files:**
    - **CPU utilization (%) in AWS instance details**
    - **htop command**
    - **loadtest.js (attempted)**

Additional criteria
------------------------------------------------

### Extensive REST API features

- **One line description: Supports per-user image filtering and structured response with metadata**
- **Video timestamp: 0:02:51**
- **Relevant files:**
    - **routes/process.js**
    - **routes/images.js**

### External API(s)

- **One line description:** Not attempted
- **Video timestamp:**
- **Relevant files:**
    - 

### Additional types of data

- **One line description: Stores both image files and structured metadata for each processed image.**
- **Video timestamp: 0:03:20**
- **Relevant files:**
    - **routes/process.js**
    - **routes/images.js**

### Custom processing

- **One line description: CPU-intensive image processing with multiple filters implemented using sharp.**
- **Video timestamp: 0:01:39 on Hoppscotch or 0:03:12 on app**
- **Relevant files:**
    - **routes/process.js** 

### Infrastructure as code

- **One line description:** Not attempted
- **Video timestamp:**
- **Relevant files:**
    - 

### Upon request

- **One line description:** Not attempted
- **Video timestamp:**
- **Relevant files:**
    - 