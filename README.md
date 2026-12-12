# A Windows .NET take on sim activation check

Verifies the buyer during SIM activation. This repo is the Windows .NET version (C#).

The customer takes a selfie that is matched to the ID scan before the number goes live.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Build and run

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

Keep the engine files next to the built executable, or the service can't find them.

## Related

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Lift whatever's useful here into your own project.
