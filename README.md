# GTA Application Portal - Iteration 1.0

## Project Overview
The **GTA Application Portal** is a centralized platform designed for George Mason University (GMU) to streamline the Graduate Teaching Assistant application process. This solution allows students to create persistent profiles and enables administrators to govern application windows, manage course sections, and archive historical data.

## Features
- **Dynamic Student Profiles**: Automatically captures demographic data and adapts to show specific fields for PhD candidates.
- **Admin Settings Panel**: Centralized control for semester configuration, application phase toggles, and data archiving.
- **Dataverse Integration**: Real-time data synchronization across all application modules.
- **Automated Validation**: Strict enforcement of GPA ranges and PDF naming conventions for resumes and transcripts.

## Repository Structure
- **/Solutions**: The unmanaged `GTAApplicationPortal_1_0_0_4_managed.zip` solution file for environment import.
- **/Source**: Unpacked code files (YAML/JSON) for version control and code review.
- **/Training**: Full PDF documentation for both System Administrators and Applicants.
- **/UAT**: Completed test scripts confirming system functionality.

## Installation Instructions
1. Download the latest solution file from the `/Solutions` directory.
2. Sign in to the [Power Apps Maker Portal](https://make.powerapps.com).
3. Ensure you are in the correct environment (e.g., CEC Production).
4. Select **Solutions** > **Import** and upload the downloaded `.zip` file.
5. Follow the prompts to establish Dataverse connections.
6. Publish all customizations.

## Maintenance
Detailed maintenance procedures (Semester updates, Course ingestion, and Archiving) can be found in the **System Administrator Training Manual**.

## Support
For technical issues regarding the GMU Power Platform environment, contact GMU ITS at support@gmu.edu.