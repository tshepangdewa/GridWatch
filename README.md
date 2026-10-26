GridWatch is a web-based electricity status visualization platform focused on Bulawayo, Zimbabwe. Its purpose is to show the reported electricity status of selected townships on a map. The platform currently monitors 20 townships: Cowdray Park, Nkulumane, Luveve, Emakhandeni, Entumbane, Pumula, Lobengula, Nketa, Magwegwe, Emganwini, Tshabalala, Sizinda, Njube, Makokoba, Mzilikazi, Matshobana, Gwabalanda, Barbourfields, Nguboyenja, and Mabutweni. More townships can be added in the future without changing the focus from Bulawayo. GridWatch is an independent project and is not an official ZESA website or service.

The website uses a simple black and white design. The map background is black, and a white outline marks the Bulawayo study area. Each monitored township is represented by a point on the map, with its name displayed nearby. A white point means electricity is ON, while a dark grey point means electricity is OFF. The system uses only these two statuses. It does not calculate electricity percentages, brightness levels, or an overall electricity status for Bulawayo. The purpose is to show the recorded status of each township separately.

The main technology stack consists of HTML, CSS, vanilla JavaScript, MapLibre GL JS, Supabase, and GeoJSON. HTML provides the structure of the website, including the map container, branding, status legend, and other interface elements. CSS controls the appearance, positioning, colours, responsiveness, popups, and interactive details. Vanilla JavaScript handles the application logic, including loading township information, creating map layers, responding to clicks, and updating the displayed status. MapLibre GL JS provides the interactive map, including zoom controls, map rendering, points, labels, and the Bulawayo boundary. It is loaded directly from a CDN, so the project does not require a JavaScript build tool.

Supabase provides the database, authentication, access control, and live data updates. The townships table stores each township's name, latitude, longitude, electricity status, reason for an outage, and last update time. The status field accepts ON or OFF. When an administrator changes a township's status, the database saves the new information. If the status is OFF, the administrator can provide a reason. The public map reads the information from Supabase and updates when changes arrive through Supabase Realtime. This allows visitors to see new status information without manually refreshing the website.

GridWatch also keeps a history of status changes. A separate township status history table records changes, timestamps, reasons, and the administrator's user ID when available. A database trigger creates history records when a township's status or reason changes. When a visitor clicks a township point, a popup displays information about that township, including its current status, last update, any outage reason, and recent status history. Where the history contains a recorded OFF period followed by an ON event, the website can calculate and display the duration of that outage.

The admin interface allows the authorised administrator to update electricity statuses. It uses Supabase authentication to verify the user's login and checks the configured administrator identity. Row Level Security, database permissions, and policies restrict which operations users can perform. Public visitors can read township information but cannot change the electricity status through the public map. Public account registration is disabled, so access to the administration interface is controlled.

The website is hosted on Vercel at [https://gridwatchzw.vercel.app](https://gridwatchzw.vercel.app?utm_source=chatgpt.com). Its source code is stored in a GitHub repository named GridWatch. Vercel is connected to GitHub, allowing changes pushed to the configured production branch to trigger new deployments automatically. Because the application uses static files, there is no need to run a build command or install tools such as Vite, React, or Node.js packages for the frontend. Supabase remains a separate hosted service for the database and authentication.

The project folder structure is:

GridWatch/\
├── .vscode/\
│   └── settings.json\
├── data/\
├── admin.html\
├── admin.js\
├── app.js\
├── index.html\
├── login.html\
├── login.js\
├── logo.svg\
├── message-circle-svgrepo-com.svg\
├── README.md\
├── style.css\
└── supabase.js

The .vscode folder contains editor settings for the development environment. The data folder is available for project data files, although the live township records are stored in Supabase. admin.html contains the administration page, and admin.js handles its login checks, township list, and status updates. app.js controls the public map, loads township data, creates the map layers and popups, and handles live updates. index.html is the public homepage, while login.html provides the administrator login page and login.js handles its authentication logic. style.css contains the website's visual styling. supabase.js creates the Supabase client used by the JavaScript modules. logo.svg contains the GridWatch branding graphic, and message-circle-svgrepo-com.svg supplies the information icon for the notice about future township additions. README.md contains project documentation.

GridWatch is designed to be straightforward to maintain. New Bulawayo townships can be added by inserting their names and coordinates into the database, then ensuring the map displays their records correctly. The project can continue growing while keeping its current technology stack, two-state electricity model, and focus on Bulawayo.
