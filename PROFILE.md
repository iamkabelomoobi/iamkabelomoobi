# Maintaining the profile graphics

The root [README.md](README.md) is the public GitHub profile for `iamkabelomoobi`. Edit [config.json](config.json) to update the banner and the three technology stack groups.

## Preview locally

Use Python 3.10 or newer to regenerate the banner and stack and run the offline tests.

```bash
python3 scripts/update_metrics.py --static-only
python3 -m unittest discover -s tests -v
```

Open the [light stack cards](assets/stack-light.svg) or [dark stack cards](assets/stack-dark.svg) directly to preview the generated SVGs at full size.

## Refresh GitHub activity

The [Update profile metrics](https://github.com/iamkabelomoobi/iamkabelomoobi/actions/workflows/profile-metrics.yml) workflow runs every six hours on the default branch. Use **Run workflow** there to refresh the graphics manually. The activity cards show a placeholder until the first successful run. The workflow uses the built-in repository token and requires permission to commit the generated SVGs.

`include_private` defaults to `false`. That mode uses the contribution data GitHub exposes to the repository token. See [SECURITY.md](SECURITY.md) for credential handling and the optional private contribution mode.

## Attribution

The generator and SVG templates are adapted from [GitHub Profile Studio](https://github.com/InfinitumForm/github-profile-studio) by Ivijan-Stefan Stipić under the [MIT License](LICENSE).
