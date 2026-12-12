# A Windows .NET take on trial participant check

Confirms a clinical-trial participant at each visit. This repo is the Windows .NET version (C#).

A selfie at check-in is matched to the enrolment photo so visits stay tied to one person.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Setup

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

Keep the engine files next to the built executable, or the service can't find them.

## See also

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Rough edges are mine; let me know and I'll patch them.
