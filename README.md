NGO---WebApp

A modern, responsive multi-page NGO/Foundation website built using HTML, CSS, and JavaScript. The project is designed for the InAmigos Foundation and includes visually engaging sections for showcasing the organization’s mission, events, volunteers, projects, gallery, and contact information.

📌 Project Overview

This website provides an elegant and responsive user interface for a non-profit organization. It focuses on:

Presenting the foundation’s mission and activities
Displaying events and projects
Managing volunteers and engagement
Providing a gallery for media content
Offering smooth navigation and modern UI animations

The website uses:

HTML5 for structure
CSS3 for styling and responsive design
Vanilla JavaScript for interactivity and animations

📂 Project Structure
InAmigos-Foundation/
│
├── index.html          # Home page
├── about.html          # About page
├── projects.html       # Projects page
├── events.html         # Events page
├── gallery.html        # Gallery page
├── volunteers.html     # Volunteers page
├── contact.html        # Contact page
│
├── style.css           # Shared stylesheet
├── main.js             # Shared JavaScript functionality
│
└── README.md           # Project documentation

✨ Features
🌐 Multi-Page Website

The project contains multiple pages for different sections of the organization:

Home
About
Projects
Events
Gallery
Volunteers
Contact

📱 Fully Responsive Design

The website is optimized for:

Desktop
Tablet
Mobile devices

Responsive layout is implemented using:

CSS Flexbox
CSS Grid
Media Queries

🎨 Modern UI Design

The website uses:

Soft color palette
Glassmorphism effects
Smooth shadows
Rounded components
Elegant typography

Fonts used:

Playfair Display
DM Sans

🚀 Interactive Features
Sticky Header

The navigation bar changes appearance while scrolling.

Mobile Navigation

Hamburger menu for mobile screens.

Scroll Reveal Animation

Elements animate into view using Intersection Observer API.

Animated Counters

Statistics counters animate dynamically.

Smooth Scrolling

Improves user navigation experience.


🛠 Technologies Used
Technology	Purpose
HTML5	Page Structure
CSS3	Styling & Layout
JavaScript (ES6)	Interactivity
Intersection Observer API	Scroll Animations
Google Fonts	Typography
📄 Pages Description
🏠 Home Page (index.html)

Contains:

Hero section
Foundation introduction
Statistics section
Call-to-action buttons
About preview

ℹ️ About Page (about.html)

Provides:

Foundation background
Mission and vision
Organization goals
Team/founder information

📁 Projects Page (projects.html)

Displays:

NGO projects
Campaign details
Social initiatives
Ongoing activities

🎉 Events Page (events.html)

Contains:

Upcoming events
Event highlights
Community programs
Participation details

🖼 Gallery Page (gallery.html)

Showcases:

Images
Media content
Foundation activities
Event photos

🙋 Volunteers Page (volunteers.html)

Includes:

Volunteer opportunities
Registration details
Community participation
Volunteer information

📞 Contact Page (contact.html)

Provides:

Contact form
Foundation details
Address information
Social connectivity

⚙️ JavaScript Functionalities

The main.js file includes:

1. Sticky Header
window.addEventListener('scroll', () => {
  hdr.classList.toggle('scrolled', window.scrollY > 20);
});
2. Mobile Navigation Toggle
hamburger.addEventListener('click', () => {
  hamburger.classList.toggle('open');
  mobileNav.classList.toggle('open');
});
3. Scroll Reveal Animation

Uses the Intersection Observer API to reveal sections on scroll.

4. Animated Counters

Dynamically increases numbers in the statistics section.

🎨 CSS Highlights

The style.css file includes:

CSS Variables
Responsive layouts
Custom shadows
Button animations
Grid systems
Typography styling
Glassmorphism effects
Hover transitions

Example:

:root {
  --amber: #E07B39;
  --green-deep: #1E4035;
  --cream: #FAF6F0;
}

📌 Future Improvements

Possible enhancements:

Backend integration
Dynamic CMS support
Database connectivity
Authentication system
Donation gateway integration
Admin dashboard
Newsletter subscription
SEO optimization
Accessibility improvements
Dark mode support

🔒 Performance & Best Practices

Implemented practices:

Semantic HTML
Reusable CSS variables
Optimized animations
Responsive design
Minimal JavaScript
Organized file structure

📷 Screenshots Suggestions

Recommended screenshots for documentation:

Home page hero section
Mobile responsive layout
Projects page
Events section
Gallery section
Volunteer page
Contact form
Animated statistics section

👨‍💻 Developer Notes

Developer Name: Manan Sharma
Linkedin : https://www.linkedin.com/in/manan-sharma-24ab20229/
Github : https://github.com/Mantechie/

This project is suitable for:

Frontend development practice
NGO/Foundation websites
Portfolio projects
Responsive web design learning
UI/UX implementation practice

📚 Learning Outcomes

By building this project, developers can learn:

Responsive web design
CSS animations
DOM manipulation
JavaScript event handling
Intersection Observer API
Multi-page website architecture
Modern UI design principles

📜 License

This project is created for educational and organizational purposes.

🤝 Contribution

Contributions and improvements are welcome.

Steps:

Fork the repository
Create a new branch
Make changes
Submit a pull request

📞 Contact

For project-related queries:
Organization: InAmigos Foundation  
Website: InAmigos Foundation Official Website : https://inamigosfoundation.org.in/ 
Live Demo: https://inamigos-webapp.netlify.app/

⭐ Acknowledgements

Special thanks to:

Open-source community
Frontend development resources
Google Fonts
Web design inspiration sources

✅ Project Status

Current Status:

✔ Frontend Completed ✔ Responsive Design Implemented ✔ Animations Added ✔ Multi-Page Structure Ready ✔ JavaScript Interactions Working