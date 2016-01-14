Here's a small list of discussion points:

 * Emails can be confusing unless clearly branded. Currently contains minimal origin branding. The alternative is to have a clear brand for the auth service itself.

 * How to deal with email security in general? Potentially, every server along the route can impersonate the user.

 * Should we tie the token to the origin? Figure out the bad scenario(s) if we don't.

 * Email input is in origin. This is unlike Persona, which only requires a button. Personally prefer the former, because browsers autofill, and microformat form annotation can accomplish the same.

 * Remaining security issues?