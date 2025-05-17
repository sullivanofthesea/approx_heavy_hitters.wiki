# Development Notes

## Architecture

- `main.go`: Entry point and CLI config
- `CMSWrapper`: Simplifies use of Count-Min Sketch
- `PercentileTree`: Tracks size distribution
- `main_test.go`: Unit tests for core logic

## Design

- Count-Min Sketch avoids tracking every path explicitly
- TreeMap avoids sorting full lists for percentiles
- Batch processing avoids unbounded memory use

## Future

- JSON output
- CI integration
- CLI help screen and exit codes