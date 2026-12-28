# Social Media and Public Publishing

Load this reference for workflows that publish posts, media, comments, replies, or messages to public or customer-visible social platforms.

### 5. Social publishing and externally visible side effects

For workflows that publish posts, media, comments, or messages to public platforms:

- Treat publication as an external side effect with reputational impact.
- Prefer a draft/review/approval gate before public publishing, especially when AI creates text or images.
- Validate platform-specific content length, required fields, media format, dimensions, permissions, and account/page identity.
- Verify that the uploaded binary or media asset is actually attached to the post. A caption mapping alone does not prove media attachment.
- Inspect each platform branch independently. One platform may succeed while another fails.
- Do not assume a Merge node means both posts succeeded. Verify the Merge mode and each platform's success response.
- Capture platform post IDs, URLs, status, and errors. Do not assume response fields such as `post_id` or `urn` exist without inspecting actual output.
- Add duplicate-publication protection using a stable content/run identifier.
- Avoid blind retries of publishing operations. Reconcile platform state first when a timeout occurs after the request may have succeeded.
- Verify that logging or spreadsheet append occurs only with an accurate per-platform status, including partial success.
- Check credential scopes, page/account permissions, and secure transport settings. Flag settings that disable TLS certificate verification as security concerns; do not overstate exploitability without further evidence.


