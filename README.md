# ClipPulse-AI

An open-source AI viral clip generator that turns long-form videos into vertical and square clips (`9:16`, `16:9`, `1:1`) for TikTok, Reels, and Shorts.

## What I Built and Why
Manually finding engaging moments in long videos, cropping them to vertical/social formats, and exporting clips for platforms like TikTok, Reels, and Shorts is slow and repetitive. I built ClipPulse-AI to automate clip discovery and formatting so creators can turn source videos into short-form clips much faster.

## Problem Solved
- Repurposing long videos into short vertical clips manually takes significant editing time.
- Formatting videos across multiple aspect ratios (`9:16`, `16:9`, `1:1`) for different social feeds can be tedious.
- Creators often want an open-source, customizable clip generation workflow rather than relying solely on closed tools.

## Tools & Technologies Used
- **Python & Backend Services:** Core application logic, video/media processing, and API/backend handling.
- **Frontend / Web Interface:** User interface for configuring and running clip generation workflows.
- **AI / Media Processing Libraries:** Automated highlight detection, framing/cropping, and clip export pipeline.

## Installation & Usage
1. Clone the repository and enter the project directory:
   git clone https://github.com/YusifMurad/ClipPulse-AI.git
   cd ClipPulse-AI
2. Follow the backend and frontend setup instructions in the project folders (`backend/` and frontend files) and install the required dependencies.
3. Start the application, provide your source video, choose your target aspect ratio (`9:16`, `16:9`, or `1:1`), and generate/export your clips.

## Challenges Faced
- **Dependency & Environment Compatibility:** Keeping backend/media packages and third-party dependencies (such as HTTP/media clients) aligned across environments can cause version conflicts.
- **Framing Across Aspect Ratios:** Converting horizontal footage into `9:16` vertical clips without cutting off important subjects or action requires careful cropping/framing logic.
- **Processing Time & Resource Usage:** Video analysis and rendering can be CPU/memory intensive depending on video length, resolution, and hardware specs.
