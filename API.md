# API Documentation

## Overview
This document outlines the API endpoints used in the project. The application primarily uses JSONP for cross-origin requests to the QQ Music API.

## Configuration
Common configuration and parameters are defined in `src/api/config.js`.

### Common Parameters
These parameters are sent with every request:

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `g_tk` | `5381` | Anti-CSRF token (default) |
| `inCharset` | `'utf8'` | Input character set |
| `outCharset` | `'utf-8'` | Output character set |
| `notice` | `0` | Notice flag |
| `format` | `'jsonp'` | Response format |

### JSONP Options
| Option | Value | Description |
| :--- | :--- | :--- |
| `param` | `'jsonpCallback'` | The name of the query parameter that specifies the callback function |
| `prefix` | `'jp'` | The prefix for the callback function name |

## Endpoints

### Music Hall (`src/api/music-hall.js`)

#### Get Banner
Retrieves the banner data for the Music Hall (Index) page.

- **Function**: `getBanner()`
- **URL**: `https://c.y.qq.com/v8/fcg-bin/musicmall.fcg`
- **Method**: JSONP
- **Request Parameters**:

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `platform` | `'yqq'` | Platform identifier |
| `loginUin` | `0` | User Login ID (0 for guest) |
| `hostUin` | `0` | Host User ID |
| `needNewCode` | `0` |  |
| `cmd` | `'pc_index_new'` | Command identifier for fetching index data |

- **Response Structure**:
  The response is a JSON object wrapped in the JSONP callback.
  ```json
  {
    "code": 0, // 0 indicates success (ERR_OK)
    "data": {
      "banner": [
        {
          "id": 123,
          "picUrl": "http://...",
          "linkUrl": "http://...",
          // ... other banner fields
        },
        // ... more banner items
      ]
      // ... other data fields
    }
  }
  ```
