# KMRL IDMS Frontend Design Guidelines

## Design Approach
**System-Based Approach**: Using Material Design principles adapted for enterprise document management. This utility-focused application prioritizes efficiency, data clarity, and professional aesthetics suitable for government/transit authority use.

## Core Design Elements

### Color Palette
**Primary Colors:**
- Brand Blue: 210 85% 45% (KMRL corporate identity)
- Deep Navy: 220 60% 20% (headers, primary text)
- Light Blue: 210 40% 95% (backgrounds, cards)

**Supporting Colors:**
- Success Green: 140 60% 40% (processing complete)
- Warning Orange: 35 80% 55% (processing/pending)
- Error Red: 0 70% 50% (failed processing)
- Neutral Gray: 220 10% 60% (secondary text, borders)

**Dark Mode:**
- Background: 220 15% 8%
- Cards: 220 10% 12%
- Text: 0 0% 95%

### Typography
**Primary Font**: Inter (Google Fonts)
**Malayalam Support**: Noto Sans Malayalam (Google Fonts)
- Headers: 600 weight, sizes 24-32px
- Body: 400 weight, 16px
- Captions: 400 weight, 14px

### Layout System
**Tailwind Spacing**: Consistent use of 4, 6, 8, 12, 16 units
- Component padding: p-6
- Section margins: my-8
- Card spacing: gap-4
- Container max-width: max-w-7xl

### Component Library

**Navigation:**
- Top navigation bar with KMRL logo and user profile
- Sidebar with collapsible sections for different views
- Breadcrumb navigation for document drill-down

**Document Components:**
- Upload dropzone with dotted border and upload icon
- Document cards showing thumbnail, title, status badge
- Progress bars for processing status
- Tabbed interface for OCR text vs. department content

**Data Display:**
- Tables with alternating row colors and hover states
- Status badges with colored backgrounds
- Confidence score indicators with progress bars
- Expandable text sections for long content

**Forms & Inputs:**
- Search bars with magnifying glass icons
- Filter dropdowns with department categories
- File input with drag-and-drop styling

**Overlays:**
- Modal dialogs for document details
- Loading spinners during processing
- Toast notifications for status updates

## Images
No large hero images required. Use small functional icons:
- KMRL logo in header (150x50px)
- Document type icons (PDF, image thumbnails)
- Upload placeholder graphics (cloud upload icon)
- Department category icons (small 24x24px icons)

## Key Design Principles
1. **Information Hierarchy**: Clear visual separation between document metadata, processing status, and content
2. **Status Communication**: Color-coded indicators for processing stages
3. **Bilingual Support**: Proper spacing and typography for Malayalam text alongside English
4. **Scan-ability**: Easy identification of document types, departments, and processing status
5. **Professional Aesthetics**: Government-appropriate styling with KMRL branding integration

## Layout Structure
- Header with navigation and branding
- Main content area with document grid/list view
- Sidebar for filters and document tree
- Footer with system information
- Modal overlays for detailed document viewing