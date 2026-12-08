## Overview
This section is deticated to deomnstrating how AI-generated code can look correct but still contain problems that developers are responsible for fixing. 

The following example containts a simple React component that my teamates from CMPSC 156 will be familiar with.

This is just a hypothetical example and not part of any specific code base
## 1. AI-Generated Code

Example prompt: create a react component that displays a course's information. 

AI output: 

```jsx
function CourseInfo({ course }) {
  return (
    <div>
      <h2>{course.title}</h2>
      <p>{course.description}</p>
    </div>
  );
}
```

A quick glance at this output could lead someone to believe that this is a correct implementation. 

However, there is a problem that might not immediately be noticed.

## 2. Identifying the Problem

If course is null or undefined, the component tries to read course.title and throws an error before it can render.

## 3. Human Review and Correction

After reviewing the code, the developer could modify the component to handle missing information.

```jsx
function CourseInfo({ course }) {
  if (!course) {
    return <p>Course information unavailable.</p>;
  }

  return (
    <div>
      <h2>{course.title}</h2>
      <p>{course.description}</p>
    </div>
  );
}
```

This version handles the case where no course object is provided. However, the developer is still responsible for considering other possible bugs or issues with the generated output. 


## 4. Applying the Checklist

Using my [Code Review Checklist](../guidelines/code-review-checklist.md), the developer should be able to answer the following questions:

- Do I understand how this implementation works?
- Does the code handle unexpected inputs?
- With a valid course, check that the title and description still display. Record what appeared.
- For the failure path, point the reviewer to the `if (!course)` guard and render `<CourseInfo course={null} />`. Expect “Course information unavailable.” Record what actually appeared and whether rendering threw an error.
- Could another developer understand and maintain this code?

## Security Review Example — HTTPS in Production

A reverse proxy can handle public HTTPS and forward requests to Express on port 3000. Check the deployment configuration to see where HTTPS is enforced. Suppose AI helped write the startup code for an Express app. The PR starts the app with `app.listen(3000)`. When you are reviewing this change, you want to know what happens when a user visits the deployed site over HTTP. The server entry point shows where Express listens. The deployment configuration shows how public requests reach it.

### Applying the Checklist

- **Where to look:** Start at the Express server entry point and trace how public requests reach the app. If a reverse proxy handles HTTPS, check its configuration. If Express uses `trust proxy`, check that the setting matches how the proxy is configured.
- **What to check:** In a test deployment that uses the same public routing as production, request the `http://` URL for one specific page and inspect the initial response.
- **Expected behavior:** The public HTTP URL redirects to the HTTPS version of the same page before serving the page.
- **What to record:** Note where HTTPS is enforced. Record the initial response’s status code and `Location` header, if present.
### Example PR Reviewer Handoff

**Reviewer focus:** Start with the server entry point and check where the deployment handles the HTTP-to-HTTPS redirect.

**Verification result:** [After testing, record the status code and redirect destination. If there was no redirect, describe what happened.]

*Inspired by Dawid Moczadło’s [“Insecure HTTP connections”](https://blog.vidocsecurity.com/blog/vibe-coding-security-vulnerabilities#1-insecure-http-connections), Vidoc Security Lab, August 18, 2025. See also [Express behind proxies](https://expressjs.com/en/guide/behind-proxies/).*

## Final Takeaway
The React example shows why I’d check both the normal case and a realistic failure path. The HTTPS example shows why I’d look at the deployment configuration as part of reviewing a security-sensitive change. In both cases, the PR author should be able to explain what they checked and what they observed.

My intention is not to suggest that AI-generated code is always incorrect but to show why developers should understand and verify their implementations instead of relying entirely on automated testing.