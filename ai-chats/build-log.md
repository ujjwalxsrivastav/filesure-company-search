# AI Chats Log — Company Search Build

## Session 1 (25 Dec 2026)
- Asked AI to rebuild company-search page to exact FileSure brief using API https://filesure.in/api/careers/companies?q=tata
- API blocked for direct curl (Cloudflare), so built flexible field mapping handling multiple possible field names (name/company_name, cin, status, state, incorporation_date, industry/business_activity, company_type, paid_up_capital)
- Features: search-as-you-type (300ms debounce), company count, filters Status/State/Business activity/Year/Company type/Paid-up capital (combined, active filter chips with remove), sort Name A-Z/Z-A/Newest/Oldest, results cards name/CIN/status/state/incorporation/industry, detail popup showing every API field, loading spinner, empty state, error state
- Plain HTML/CSS/JS, single index.html, FileSure-style clean professional design
