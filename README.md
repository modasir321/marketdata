# Calgary Data Viewer

A modern, interactive web application to view and explore location data from Calgary.

## Features

- 📊 **Interactive Data Table** - View all locations in a clean, sortable table
- 🔍 **Real-time Search** - Search by name, city, category, or description
- 🎯 **Advanced Filtering** - Filter by city, category, and status
- 📈 **Statistics Dashboard** - View total locations, filtered count, and active locations
- 🎨 **Modern UI** - Beautiful, responsive design that works on all devices
- 🏷️ **Status Badges** - Color-coded status indicators (Active, Inactive, Under Construction)

## Getting Started

### Prerequisites

- Python 3.x (for running the local server)
- A modern web browser

### Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/calgary-data-viewer.git
cd calgary-data-viewer
```

2. Run the local server:
```bash
python server.py
```

3. Open your browser and navigate to `http://localhost:8000`

Alternatively, you can open `index.html` directly in your browser (though some browsers may have CORS restrictions when loading CSV files).

## Project Structure

```
calgary-data-viewer/
├── Calgary_Data.csv    # Location data
├── index.html          # Main web application
├── server.py           # Python HTTP server
├── README.md           # This file
└── .gitignore          # Git ignore rules
```

## Usage

- **Search**: Type in the search box to filter locations by name, city, category, or description
- **Filter**: Use the dropdown menus to filter by specific city, category, or status
- **View Details**: Hover over the "Info" column to see full descriptions
- **Visit Websites**: Click the "Visit" link to open location websites

## Technologies Used

- HTML5
- CSS3 (with modern gradients and animations)
- Vanilla JavaScript (no frameworks required)
- Python (for local development server)

## License

This project is open source and available for use.

