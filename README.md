MoodJournal - Emotion Tracking Application

MoodJournal is a responsive web application designed to help users track their emotional well-being through daily journal entries and mood logging. The application provides insightful analytics and AI-powered pattern recognition to help users understand their emotional trends over time.

✨ Features
Mood Tracking: Log daily emotions with intuitive mood selection (Happy, Sad, Anxious, Angry, Tired)

Journal Entries: Record detailed thoughts and feelings with each mood log

Data Persistence: All entries are securely stored in your browser's local storage

Historical View: Browse through past entries with a clean, organized timeline

AI-Powered Analysis: Get insights into your mood patterns with simulated AI analysis

Visual Statistics: View mood distribution and trends with easy-to-understand charts

Responsive Design: Works seamlessly on desktop, tablet, and mobile devices

No Backend Required: Fully functional as a standalone frontend application

🚀 Getting Started
Prerequisites
A modern web browser (Chrome, Firefox, Safari, Edge)

No additional installations required

Installation
Clone or download the repository

Open index.html in your web browser

Start tracking your moods immediately!

Alternatively, you can deploy the application to any web server.

📖 How to Use
Create a New Entry:

Select your current mood from the emoji options

Write about your day or current feelings in the journal textarea

Click "Save Entry" to store your entry

Review Past Entries:

View your history in the "Recent Entries" section

See the date, mood, and content of each entry

Delete entries if needed using the × button

Analyze Your Patterns:

Select a time range (7, 30, or 90 days)

Click "Analyze Mood Patterns" to generate insights

Review the AI-generated analysis of your emotional trends

View Statistics:

Check the Mood Statistics card to see your mood distribution

Identify your most common moods and percentages

🛠️ Technology Stack
Frontend: HTML5, CSS3, JavaScript (ES6+)

Icons: Font Awesome 6.4.0

Storage: Browser LocalStorage API

Styling: Custom CSS with CSS Variables for theming

No External Dependencies: Pure vanilla JavaScript implementation

🎨 UI/UX Features
Clean, modern interface with a calming color scheme

Responsive design that works on all device sizes

Intuitive mood selection with visual feedback

Smooth animations and transitions

Notification system for user feedback

Accessible design patterns

🔧 Customization
The application can be easily customized through CSS variables in the :root selector:

css
:root {
    --primary: #6d5dfc;
    --primary-dark: #5b4ee4;
    --secondary: #8f7df3;
    --text: #333;
    /* More variables... */
}
📊 Data Structure
Entries are stored in localStorage with the following structure:

javascript
{
    id: timestamp,
    mood: "happy", // or "sad", "anxious", "angry", "tired"
    content: "Journal entry text",
    date: "ISO date string"
}
🌟 Future Enhancements
Export functionality for entries (CSV/PDF)

Data visualization charts and graphs

Mood reminders and notifications

Password protection for entries

Cloud synchronization option

Printable reports

Mood correlation tracking with external factors (weather, sleep, etc.)

🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

Fork the project

Create your feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

📄 License
This project is licensed under the MIT License - see the LICENSE.md file for details.

🆘 Support
If you have any questions or issues, please open an issue in the GitHub repository.

🙏 Acknowledgments
Icons provided by Font Awesome

Color scheme inspired by modern mental health applications

UI patterns based on best practices for journaling applications

