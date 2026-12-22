# Taegan Irving’s portfolio

[Visit the live site](https://taeganirving.github.io/Personal-Website/)

I’m studying computer science at BYU-Idaho and graduating in December 2027. I’m seeking Seattle-area roles starting in January 2028, especially in aviation software, data systems, and automation.

## Projects

- **Internship Agent** tracks applications and explains job matches. The dashboard is private and the code is public. Expand the project card for implementation and testing details.
- **E-Commerce Price Tracker** collects and analyzes pricing data. The price-history phase is in progress.
- **52 Weeks of Code** begins in January 2027 with weekly computer science practice.
- **9 Agentic Roles** describes a workflow for planning, testing, and reviewing AI-assisted development.
- **Wake Up** is a Godot horror game in a private repository. A demo is planned after the Winter 2027 build.
- **RabbitHole** tracks online research. I’m polishing the MVP.

## Structure

The site uses HTML, CSS Grid, Flexbox, and a hand-coded SVG icon. Section links lead to my background, projects, experience, and contact options. Social previews use the existing portrait.

```text
.
├── index.html
├── styles.css
├── favicon.svg
├── Images/
│   └── taegan-irving.jpg
└── README.md
```

## Local setup and deployment

```sh
git clone https://github.com/Taeganirving/Personal-Website.git
cd Personal-Website
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local site](http://127.0.0.1:8000/). GitHub Pages automatically deploys pushes to `main`. There is no build step.

## Accessibility and layout

Press Tab to reveal the skip link. Keyboard focus has a cyan outline. Reduced motion disables smooth scrolling, transitions, and hover movement. The hero paragraph uses light blue text for contrast against the dark background.

At 1500px and below, the hero spacing adjusts and code wraps. At 1150px and below, navigation can wrap, the header scrolls with the page, and the project grid drops from three columns to two. At 600px and below, projects, hero buttons, and contact links stack vertically.

## Privacy

The site uses no analytics or tracking. Google Fonts is the only third-party service requested on page load. My contact email is public by choice. No resume is published.
