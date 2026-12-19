# Privacy Policy for Octane Solutions Apps  
This policy covers **Car Services** (`com.octane.mint`) and **Octane Attendant** (`com.octaneattendant`), published by Octane Solutions.  
**Last Updated:** December 17, 2026  

## 1. Data We Collect  
### Camera Access  
- Used to capture:  
  - **Odometer readings** (to verify mileage).  
  - **Service invoices** (to extract details via OCR).  

### Storage Permission  
- Saves images locally on your device for future reference.  

### Uploaded Images  
- **Images are temporarily uploaded to our secure servers** for OCR processing (text extraction).  

## 2. How We Use Data  
### OCR Processing  
- Uploaded images are processed using GCP OCR to extract:  
  - Mileage data (from odometer images).  
  - Service details (from invoices).  
- **Extracted text is stored** in your accoun for service history tracking.  

### Image Storage & Retention  
- **Uploaded images are retained** to maintain service records (unless deleted by you).  
- **Extracted text is retained** to maintain service records (unless deleted by you).  

### Third-Party Services  
- We use AWS S3 for secure image storage.  
- OCR processing relies on Google Cloud Vision (data is encrypted in transit).  

### App Updates and Diagnostics  
- To fix problems without waiting for a new store release, the app can receive **bug fixes from Octane**. Each fix is
  **digitally signed** by Octane, and the app checks the signature before using it.  
- To find out whether a fix is available and whether it works, the app sends to Octane's update service:  
  - an **identifier created when the app is installed** (a random value, reset when the app is reinstalled);  
  - the app's **version** and which fix it is running;  
  - **technical information when a fix fails**, such as the name of the error and where in the app it happened.  
- It does **not** send your name, contact details, location or anything you type.  
- This data is sent over an **encrypted connection (HTTPS)**, is processed for Octane by **Vercel and Supabase in the
  European Union**, is **not sold or used for advertising**, and is **kept for 90 days**, then deleted automatically.  

## 3. Data Security  
- Images are transmitted via **HTTPS** and encrypted at rest (**AES-256**).  
- **No raw images are shared** with third parties (only OCR results).  

## 4. Your Rights  
- **Opt out**: Disable camera/storage permissions (limits functionality).  
- **Request data export**: Contact us for a copy of your records.  
- **Request deletion** of your app update and diagnostics data: email **mohamed.othman@octane-tech.io**.  

## 5. Contact Us  
For privacy requests or questions:  
📧 **Email:** mohamed.othman@octane-tech.io  
🏢 **Address:** Octane Solutions, 5A by Waterway, Building C, Cairo, Egypt  
