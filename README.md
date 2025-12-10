# Raon Private Town Golf Administrator Page

## Project Overview
This project provides an administrator interface for the Raon Private Town Golf reservation and queuing system. It allows administrators to manage unique ID registrations, same-day reservations, and member information.

## Current Features

### 1. Unique ID Registration Management (고유번호등록관리)
- **Entry URI**: `admin.html` (Default tab)
- **Features**:
  - View list of registered unique IDs (`raon_queue` table).
  - Filter by status (Waiting, Completed, Cancelled). 'Completed' includes 'Updated' records.
  - Register new unique ID applications.
  - Edit or delete existing applications.
  - **Generate Images**: Create daily reception status images (`접수현황`) and exclusion lists (`제외명단`).
  - **Excel Download**: Export the list to Excel.

### 2. Same-Day Registration Management (당일등록)
- **Entry URI**: `admin.html` -> '당일등록' Tab
- **Features**:
  - View list of same-day registrations (`raon_sameday` table).
  - Register new same-day applicants (with auto-complete for members).
  - **Excel Download**: Export same-day lists with dynamic columns for companions.
  - **Filter**: View by specific date.

### 3. Member Information Management (회원정보관리)
- **Entry URI**: `admin.html` -> '회원정보관리' Tab
- **Features**:
  - **Member List**: View all registered members (sorted by Dong-Ho).
  - **Pagination**: Displays 100 members per page for better performance.
  - **Search**: Real-time filtering by name or Dong-Ho.
  - **Manual Registration**: Add single member families (Designated + Family members).
  - **Excel Import**: Bulk register members via Excel file (Auto-detects headers: '이름', '동호수').
  - **Excel Export**: Download current member list.
  - **Autocomplete**: Integration with registration forms to auto-fill contact and address info.

## Recent Updates (2025-12-05)
- **Fixed "Load Failed" Error**: Reduced API fetch limit to 1000 to prevent timeout/overflow errors (422) on the member list.
- **Pagination Added**: Member list now supports pagination (100 items per page) instead of infinite scroll.
- **UI Improvements**: Added page navigation controls below the member table.
- **Logic Fixes**: 
  - Resolved tab switching conflicts.
  - Enhanced Excel import to handle header detection more robustly.
  - Added visual feedback (spinner) during data loading and import.

## Data Models
- `raon_queue`: Stores advance reservation queue data.
- `raon_sameday`: Stores same-day visit data.
- `raon_members`: Stores resident/member information (Dong-Ho, Names, Contact).

## Public URLs
- **Production**: `[Published URL]`
- **API Endpoint**: `/tables/{table_name}`
