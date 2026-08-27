📌 TripTrak
A modern travel tracking application built with Django that allows users to organize their trips, create detailed notes with images and ratings, and keep track of all their adventures in one place.

✨ Features
User Authentication - Secure login/signup system

Trip Management - Create, edit, and delete trips with city, country, and date information

Note System - Add detailed notes to each trip with:

Descriptions

Images

Ratings (1-5 scale)

Categories (Events, Dining, Experiences, General)

User Dashboard - Personalized dashboard showing only your trips

Responsive Design - Built with Tailwind CSS for mobile and desktop

Image Uploads - Attach photos to your travel notes

🚀 Quick Start
Prerequisites
Python 3.8+

Django 4.0+

Pillow (for image handling)

Installation
Clone the repository

bash
git clone https://github.com/yourusername/triptrak.git
cd triptrak
Create a virtual environment

bash
# Windows
python -m venv env
env\Scripts\activate

# macOS/Linux
python3 -m venv env
source env/bin/activate
Install dependencies

bash
pip install django Pillow crispy-tailwind django-crispy-forms
Apply migrations

bash
python manage.py makemigrations
python manage.py migrate
Create a superuser (optional but recommended)

bash
python manage.py createsuperuser
Run the development server

bash
python manage.py runserver
Visit http://127.0.0.1:8000 in your browser

📁 Project Structure
text
triptrak/
├── config/
│   ├── settings.py         # Django settings
│   ├── urls.py            # Main URL configuration
│   └── wsgi.py            # WSGI configuration
├── trip/
│   ├── admin.py           # Admin configuration
│   ├── models.py          # Trip & Note models
│   ├── views.py           # View logic
│   ├── urls.py            # App URL configuration
│   └── tests.py           # Test cases
├── templates/
│   ├── trip/
│   │   ├── _base.html     # Base template with sidebar
│   │   ├── index.html     # Landing page
│   │   ├── trip_list.html # Trips dashboard
│   │   ├── trip_form.html # Trip create/update form
│   │   ├── trip_detail.html # Trip detail view
│   │   ├── note_list.html # Notes dashboard
│   │   ├── note_form.html # Note create/update form
│   │   └── note_detail.html # Note detail view
├── media/
│   └── notes/             # Uploaded images
├── db.sqlite3             # SQLite database
└── manage.py
🎨 Usage
Creating an Account
Visit the homepage

Click "Signup" to create an account

Log in to access the dashboard

Managing Trips
From the dashboard, click "New Trip +"

Fill in:

City: Destination city

Country: Country code (e.g., US, FR, JP)

Start Date: Trip start date

End Date: Trip end date

View your trips in "My Trips" section

Edit or delete trips from the detail page

Adding Notes
Click "New Note +"

Select a trip from the dropdown (only your trips appear)

Fill in:

Name: Note title

Description: Detailed description

Type: Choose from Event, Dining, Experience, or General

Image: Upload a photo (optional)

Rating: Rate from 1 to 5

View notes in "My Notes" section

Filter notes by trip in the trip detail view

🔧 Models
Trip
Field	Type	Description
city	CharField	Destination city
country	CharField	Country code (2 chars)
start_date	DateField	Trip start date
end_date	DateField	Trip end date
owner	ForeignKey	User who owns the trip
Note
Field	Type	Description
trip	ForeignKey	Related trip
name	CharField	Note title
description	TextField	Detailed description
type	CharField	Category (Event/Dining/Experience/General)
img	ImageField	Optional image upload
rating	PositiveSmallIntegerField	Rating (1-5)
🔒 Security
User authentication required for all features

Ownership verification - users can only see/edit their own trips

CSRF protection on all forms

Image validation through Pillow

📱 Responsive Design
The application features a responsive layout:

Desktop: Sidebar navigation with content area

Mobile: Collapsible sidebar with full-width content

Optimized for all screen sizes

🎨 Customization
Adding Note Categories
Edit models.py in the EXCURSIONS tuple:

python
EXCURSIONS = (
    ('event', 'Event'),
    ('dining', 'Dining'),
    ('experience', 'Experience'),
    ('general', 'General'),
)
Styling
All templates use Tailwind CSS. Customize by:

Editing _base.html for the main layout

Modifying individual template files

Adjusting colors and styling in the CSS classes

🖼️ Image Handling
Images are stored in the media/notes/ directory

Supported formats: JPEG, PNG, GIF, etc.

Images are optional - placeholder shown when no image exists

Auto-resizing can be added through Django's ImageField options

🤝 Contributing
Fork the repository

Create a feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

📝 License
This project is open source and available under the MIT License.

🙏 Acknowledgments
Built with Django

Styled with Tailwind CSS

Forms styled with Crispy Forms

Made by Meher Labidi
