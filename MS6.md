# Value Proposition
Our solution combines instant connectivity, clear instructions, and practical training tools in one platform, strengthening the university’s safety culture and reducing response time when it matters most.

Specifically, the value proposition is:

For university students and professors who struggle with unclear emergency protocols, slow communication, and lack of first-aid knowledge, the Brigade App is a safety and training platform that provides instant connectivity, clear instructions, and practical tools to act quickly during emergencies. Unlike general emergency apps or informal channels like WhatsApp, it is designed specifically for the university context, with offline access, real-time coordination, and voice-guided support to strengthen the campus safety culture.

# Aspects of the UI/UX design

* **Colour palette and rationale:** Base colors black and white for clarity:
1. red for urgency and emergencies
2. blue for trust and reliability
3. pastel tones for a friendly
4. simple and usable interface interface.

* **Fonts:** Only Spline Sans used, bold weight for titles to create hierarchy. We choose this font for a clean and modern design ensures readability on all screens.

* **Icons and images:** Minimal and intuitive icons for fast recognition, supportive images (example the CPR guide) to illustrate critical steps and improve accessibility.

* **UI prototype (Figma):** Built in Figma during MS5, it integrates professor feedback such as improved emergency button, better notification placement, and clearer report flows.

* **Navigational patterns:** Bottom navigation bar for main sections (emergency, protocols, training, notifications, profile) plus internal links/buttons for detailed flows.

## (i) colour palette and its rationale
<img width="308" height="507" alt="Screenshot 2025-09-11 at 9 54 45 PM" src="https://github.com/user-attachments/assets/084e636a-7ef1-4180-8218-3ba14f56ec85" />


Our color palette contains:
* **Base colors:** black and white, mainly used for he background and font color.
* **Primary Accent Colors:** bright red used for urgent and alert buttons and blue as an accent color in buttons, progress bar, etc.
* **Secondary / Supportive Colors:** pastel tones that don’t bring too much attention and prevent the app from feeling intimidating/scary or not friendly.

The red color (#E24842) was chosen because it is universally associated with emergencies, warnings, and urgency. In our app, it highlights the most critical actions, such as emergency buttons or alerts, so users can quickly recognize where to go in stressful situations. Using red in these contexts helps reduce reaction time and ensures that urgent information is never overlooked.

On the other hand, the blue accent (#2762EA) conveys a sense of trust, security, and reliability, which balances the strong impact of red. Together with the softer pastel tones, this combination creates a design that is not intimidating but still communicates seriousness when it matters. This approach makes the app both approachable for daily use and effective in guiding users during emergencies.

## (ii) fonts

We chose Spline Sans as the only font for the app because it is a modern, clean, and highly legible typeface. Its simple shapes make it easy to read on screens of different sizes, which is critical in an emergency app where information must be understood quickly and without confusion.

For titles and headings, we use the font in bold weight. This creates a clear hierarchy and allows users to easily distinguish the most important information, such as alerts, section names, or emergency instructions. By keeping one single font family with different weights, the design stays consistent, minimal, and user friendly.


The font that was used for the headings is: Spline Sans. 

<img width="1406" height="506" alt="image" src="https://github.com/user-attachments/assets/e786cf32-55cb-4c6f-91d2-0f7f99d3a77b" />


For the other parts of the app Spline Sans was also used.


<img width="1594" height="831" alt="image" src="https://github.com/user-attachments/assets/e5891f29-5e85-4433-a892-d30f2c774894" />


## (iii) icons and images:

<img width="635" height="505" alt="image" src="https://github.com/user-attachments/assets/cb16f375-1d3d-4f2e-9fc9-a90274b2eb33" />


<img width="701" height="683" alt="image" src="https://github.com/user-attachments/assets/77171f69-3ebb-4ff5-89b8-2b4041b58470" />



The icons in the app were selected to be clear, minimal, and intuitive, making navigation fast even in stressful situations. Each icon represents a key section of the app: training, protocols, notifications, alerts, and profile. Their simple shapes avoid distraction and ensure that users immediately understand the function without needing extra explanation.

<img width="439" height="830" alt="image" src="https://github.com/user-attachments/assets/aa8282af-01e7-4720-8ed8-3c2ac7d4b2d6" />


The images, such as those used in the CPR guide and emergency sections, provide visual support to the written instructions. They help users recognize correct actions, like body position or steps to follow in first aid. By combining text, icons, and images, the interface communicates effectively with different types of users, ensuring both clarity and accessibility.


## (iv) UI prototype (i.e figma):

Figma link:
https://www.figma.com/proto/su9X3yBpbs619vBRhoson7/Brigada-App?node-id=0-1&t=nrSYaz3mYDJfWVta-1

Note: The prototype was created last week as part of MS5, and we included several improvements based on Professor Mario’s feedback. We added more shadow to the emergency button so it looks clearly like a button, and we moved the notification icon to the top for better visibility. We also made a distinction between an emergency report and a post-emergency report (follow-up attention), and added the option for dictating reports by voice. For users, we included an easier way to identify who is on duty, with their extension and contact information. Finally, we considered the hypothetical case of incidents outside the university perimeter, and planned a feature to contact a campus monitor in those situations.

## (v) navigational pattern

The navigational patterns in our prototype are based on a bottom navigation bar (navbar) and internal links. The navbar provides constant access to the main sections of the app, such as emergency, protocols, training, notifications, and profile. This ensures that users can move quickly between critical features without confusion.

In addition, links and buttons within each section guide the user to more detailed screens, like specific emergency protocols or training modules. This combination of a fixed navbar and contextual links creates a simple and intuitive navigation flow, reducing the number of steps needed to reach vital information during emergencies.