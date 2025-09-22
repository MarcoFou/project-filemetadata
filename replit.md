# File Metadata Microservice

## Overview
This is a Node.js/Express application that provides a file metadata microservice. Users can upload files and receive metadata information including filename, file type, and file size. This project was imported from a GitHub repository and configured for the Replit environment.

## Project Architecture
- **Backend**: Node.js with Express framework
- **File Upload**: Multer middleware for handling multipart/form-data
- **Frontend**: Static HTML/CSS served by Express
- **Port**: Configured to run on port 5000 for Replit environment
- **Host**: Binds to 0.0.0.0 to work with Replit's proxy system

## Recent Changes
- 2025-09-22: Initial import and setup completed
  - Added multer dependency for file upload functionality  
  - Implemented `/api/fileanalyse` endpoint for file metadata extraction
  - Configured server to bind to 0.0.0.0:5000 for Replit compatibility
  - Set up workflow and deployment configuration
  - Updated .gitignore to exclude uploads directory

## API Endpoints
- `GET /`: Serves the main HTML interface
- `POST /api/fileanalyse`: Accepts file uploads and returns metadata (name, type, size)

## User Preferences
- Prefers working with existing project structure and dependencies
- Focus on functionality over documentation unless explicitly requested

## Dependencies
- express: Web framework
- cors: Cross-origin resource sharing
- multer: File upload handling
- dotenv: Environment variable management