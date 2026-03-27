# Hadith Files Implementation Guide

## Overview
This guide explains how to implement hadith files using CDN (jsDelivr) with the fetch method in your app.

## Prerequisites
- Hadith data files hosted on jsDelivr CDN
- Modern browser with ES6 support
- Internet connectivity for CDN access

## Implementation Steps

### 1. Setup CDN URL
```javascript
const HADITH_CDN_URL = 'https://cdn.jsdelivr.net/gh/{username}/{repo}@{version}/hadith/';
```

Replace:
- `{username}` - Your GitHub username
- `{repo}` - Your repository name
- `{version}` - Release version (e.g., `v1.0.0` or `main`)

### 2. Fetch Hadith Data
```javascript
async function fetchHadithData(collection, bookNumber) {
  try {
    const url = `${HADITH_CDN_URL}${collection}/book_${bookNumber}.json`;
    const response = await fetch(url);
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Error fetching hadith data:', error);
    return null;
  }
}
```

### 3. Create a Hadith Manager Class
```javascript
class HadithManager {
  constructor(cdnUrl) {
    this.cdnUrl = cdnUrl;
    this.cache = new Map();
  }

  async getHadith(collection, bookNumber, hadithNumber) {
    const cacheKey = `${collection}_${bookNumber}_${hadithNumber}`;
    
    if (this.cache.has(cacheKey)) {
      return this.cache.get(cacheKey);
    }

    const bookData = await fetchHadithData(collection, bookNumber);
    if (bookData) {
      const hadith = bookData.hadiths?.find(h => h.number === hadithNumber);
      this.cache.set(cacheKey, hadith);
      return hadith;
    }
    
    return null;
  }

  clearCache() {
    this.cache.clear();
  }
}
```

### 4. Usage Example
```javascript
const manager = new HadithManager(HADITH_CDN_URL);

// Fetch a specific hadith
manager.getHadith('sahih_bukhari', 1, 1)
  .then(hadith => {
    console.log('Hadith:', hadith);
    // Display hadith in UI
  })
  .catch(err => console.error(err));
```

## File Structure
```
hadith/
├── sahih_bukhari/
│   ├── book_1.json
│   ├── book_2.json
│   └── ...
├── sahih_muslim/
│   ├── book_1.json
│   └── ...
└── package.json
```

## JSON Format
```json
{
  "collection": "sahih_bukhari",
  "book": 1,
  "hadiths": [
    {
      "number": 1,
      "text": "Hadith text here",
      "narrator": "Narrator name",
      "grade": "Sahih"
    }
  ]
}
```

## Error Handling
- Implement retry logic for failed requests
- Use local fallback data if CDN is unavailable
- Log all errors for debugging
- Implement request timeout handling

## Performance Optimization
- Use caching to store fetched data
- Implement lazy loading for large collections
- Compress JSON files with gzip
- Use HTTP/2 for faster parallel requests

## Security Considerations
- Validate all fetched data before use
- Use HTTPS for all CDN requests
- Implement CORS headers correctly
- Sanitize HTML if displaying hadith text in DOM

## Testing
```javascript
// Test fetch
describe('HadithManager', () => {
  it('should fetch hadith data from CDN', async () => {
    const manager = new HadithManager(HADITH_CDN_URL);
    const hadith = await manager.getHadith('sahih_bukhari', 1, 1);
    expect(hadith).toBeDefined();
  });
});
```

## References
- [jsDelivr Documentation](https://www.jsdelivr.com/)
- [Fetch API MDN](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [CORS Documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
