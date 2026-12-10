# Development Roadmap

## Baseline

- Upstream version: v2.7.1
- Upstream commit: 5874890
- Development branch: feature/api-enhancements

## Completed

- [x] Implement full API pagination
- [x] Add pagination tests
- [x] Pass GitHub Actions validation
- [x] Validate pagination against the live API on H128

## Planned improvements

- [ ] Add API diagnostic logging
- [ ] Optimize schedule pagination
  - Track configured operators and queues
  - Cache page locations
  - Support multiple queues per region
  - Fall back to full pagination when necessary
  - Separate discovery and operational caches
- [ ] Support personal API keys through the HA UI
- [ ] Add API quota diagnostic sensor
- [ ] Implement natural sorting of schedule queues

## Release preparation

- [ ] Complete automated testing
- [ ] Validate periodic polling on H128
- [ ] Verify multiple-queue support
- [ ] Update documentation
- [ ] Update version and changelog
- [ ] Merge development branch into main
- [ ] Publish GitHub Release
- [ ] Verify Marketplace installation and updates

## Security requirements

- Never commit personal API keys
- Never log credentials or authorization headers
- Never log raw API response bodies

## Test environment

H128 currently runs a manually patched v2.7.1 with:

- Full API pagination
- Temporary diagnostic logging
- Personal API key configured locally