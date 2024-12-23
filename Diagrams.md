# UML Class Diagram for LinkCut Project

This diagram represents the key classes and their relationships in the LinkCut project, which includes the main functionalities such as shortening URLs, validating URLs, and managing the link repository.


![Class Diagram](https://raw.githubusercontent.com/hamxy/LinkCut/refs/heads/main/docs/class-diagram.drawio.png)


## Overview of the Diagram

The diagram includes the following key components:

- **Link**: Represents the URL that is being shortened.
- **LinkService**: Handles the logic of shortening the link, validating it, and interacting with the repository.
- **LinkRepository**: Interacts with the database for storing and retrieving shortened links.
- **LinkController**: The REST controller responsible for handling HTTP requests related to link shortening.
- **UrlValidator**: A helper class used to validate the correctness and safety of URLs using external services like Google Safe Browsing.
- **GoogleSafeBrowsingService**: A third-party service used for checking the safety of URLs.
- **ShortUrlResponse**: Represents the response returned when a shortened URL is requested.
- **OriginalUrlResponse**: Represents the response returned when the original URL is requested.
- **OriginalUrlRequest**: Represents the request body for submitting a URL to be shortened.
- **ShortUrlRequest**: Represents the request body for submitting a custom shortened URL.

## Diagram Description

### 1. **Link**
- **Attributes**: 
    - `originalUrl`: The original URL before shortening.
    - `shortenedLink`: The shortened version of the URL.
    - `expirationDate`: The expiration date for the shortened URL.
- **Methods**:
    - Getters and setters for `originalUrl`, `shortenedLink`, and `expirationDate`.

### 2. **LinkService**
- **Attributes**:
    - `linkRepository`: Responsible for accessing and manipulating `Link` entities in the database.
    - `urlValidator`: Used to validate the URL format and check its safety using the `GoogleSafeBrowsingService`.
- **Methods**:
    - `shortenUrl()`: Shortens a given URL.
    - `getOriginalUrl()`: Retrieves the original URL for a given shortened URL.
    - `deleteExpiredLinks()`: Removes links that have expired.

### 3. **LinkController**
- **Attributes**:
    - `linkService`: Used to call methods from the `LinkService` to process URL shortening requests.
- **Methods**:
    - `shortenUrl()`: API endpoint for shortening URLs.
    - `getOriginalUrl()`: API endpoint for retrieving the original URL.

### 4. **LinkRepository**
- **Methods**:
    - `save(Link link)`: Saves a `Link` entity to the database.
    - `findByShortenedLink(String shortenedLink)`: Retrieves a `Link` entity based on its shortened link.
    - `deleteByExpirationDateBefore(LocalDate date)`: Deletes links that have expired.

### 5. **UrlValidator**
- **Attributes**:
    - `googleSafeBrowsingService`: Checks the safety of a URL using the Google Safe Browsing service.
- **Methods**:
    - `validateUrl(String url)`: Validates the URL format and checks its safety using the `GoogleSafeBrowsingService`.

### 6. **GoogleSafeBrowsingService**
- **Methods**:
    - `checkUrlSafety(String url)`: Checks whether the URL is flagged as unsafe by Google Safe Browsing.

## Conclusion

This diagram provides a high-level view of the class structure and interactions within the LinkCut project. It shows how the different components work together to achieve the main functionality of the project, including link shortening, validation, and repository management.