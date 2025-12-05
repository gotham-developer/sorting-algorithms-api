# Sorting Algorithms API

A structured JSON-based dataset containing detailed information about commonly used sorting algorithms.  
The project focuses on clean organization, predictable schema, and multipurpose usage across educational tools, visualizers, and backend services.

## Features

- Dataset for six major sorting algorithms  
- Best, average, and worst-case time complexity  
- Space complexity, stability, and in-place indicators  
- Code examples in five languages:  
  - C  
  - C++  
  - Java  
  - Python  
  - JavaScript  
- Consistent JSON structure suitable for:  
  - Sorting visualizers  
  - Teaching and learning tools  
  - Backend systems  
  - Benchmarking utilities  

## File Structure

```
.
├── algorithms.json   # Main API dataset
└── README.md         # Documentation
```

## algorithms.json Overview

Each algorithm definition follows a clear schema:

- `name` — Algorithm name  
- `description` — Brief summary of the approach  
- `time_complexity` — Best, average, and worst-case performance  
- `space_complexity` — Auxiliary memory usage  
- `in_place` — Whether the algorithm operates in place  
- `stable` — Whether the algorithm is stable  
- `code` — Samples in C, C++, Java, Python, and JavaScript  

## Usage

1. Clone or download the repository.  
2. Import or fetch `algorithms.json` in your application.  
3. Use the metadata for implementation, visualization, or study.

Example (JavaScript):

```javascript
import data from './algorithms.json';

console.log(data.algorithms[0].name);
```

## Future Enhancements

- Add Counting, Radix, and Bucket Sort  
- Add classification tags  
- Add language-specific metadata  
- Introduce API versioning  
- Optional hosted public endpoint  

## License

This project is available for educational and development use.  
You may freely modify or extend it as needed.
