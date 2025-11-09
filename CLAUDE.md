# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Boiler Comparison Web Application** - A consumer-focused platform for comparing different boiler types and connecting users with local installers.

### Purpose
Provide objective information to help consumers make informed decisions about boiler installations by comparing:
- Gas boilers (가스보일러)
- Electric boilers (전기보일러)
- Heat pumps (히트펌프)
- Ion heating boilers (이온히팅보일러)

### Key Features
1. **Objective Information Display**: Present certification data and official test reports for each boiler type
2. **Consultation Request System**: Users can upload installation site photos, input area size (평수), and request expert advice
3. **Installer Network**: Display nearby installation companies with contact information
4. **Future Mobile App**: Current web app will transition to mobile app after market validation

## Project Context

### Language & Localization
- **Primary Language**: Korean (ko-KR)
- All user-facing content must be in Korean
- Use Korean terminology for boiler types and technical specifications
- Maintain professional tone suitable for consumer decision-making

### Certification Data Management
- **Location**: `data/` directory
- **Example**: Ion heating boiler certification is in `data/KCL PoC test report_en.pdf`
- Each boiler type should have associated certification documents and summaries
- Display certification badges/indicators prominently for credibility

### Deployment Strategy
- **Initial**: Web application deployed via GitHub Pages
- **Future**: Native mobile app after market validation
- Architecture should support progressive web app (PWA) capabilities for smooth transition

## Development Guidelines

### Technology Considerations
When selecting frameworks and tools, prioritize:
1. **GitHub Pages compatibility** for initial deployment
2. **Mobile-responsive design** (future mobile app compatibility)
3. **Korean language support** and proper font rendering
4. **Image upload and handling** (installation site photos)
5. **Geolocation capabilities** (finding nearby installers)
6. **PDF/document display** (certification reports)

### Core Functionality Implementation

#### Boiler Comparison System
- Create structured data for 4 boiler types
- Include specifications, pros/cons, efficiency ratings
- Link to certification documents in `data/` folder
- Provide objective comparison metrics (energy efficiency, cost, installation requirements)

#### Consultation Request Flow
```
User Photo Upload → Site Details Input (평수, location, etc.) →
Expert Review → Boiler Recommendation → Installer Connection
```

#### Installer Network
- Location-based search/filtering
- Contact information display
- Integration with mapping services for nearby installer discovery

### Content Management
- Certification document summaries should be concise and consumer-friendly
- Technical specifications need Korean translations
- Use visual comparisons (charts, icons) for better user comprehension

## Project Structure Recommendations

Since this is a new project, consider organizing as:
```
/
├── data/                    # Certification documents and boiler data
├── src/                     # Source code
│   ├── components/          # Reusable UI components
│   ├── pages/              # Main application pages
│   ├── assets/             # Images, fonts, static resources
│   └── utils/              # Helper functions
├── public/                  # Static files for deployment
└── docs/                    # Additional documentation
```

## Important Notes

- All Korean text must use proper honorifics for professional consumer communication
- Maintain objectivity - avoid favoring any specific boiler type
- Ensure mobile responsiveness from the start (future mobile app)
- Implement proper image compression for photo uploads
- Consider accessibility standards for wider reach

## Reference Documents

- **작성지침.md**: Original project requirements (Korean)
- **data/KCL PoC test report_en.pdf**: Example certification document for ion heating boiler
