---
layout: post
title: From Google Maps to GPX
description: How GPXify keeps the route Google Maps picked and adds elevation for each track point.
date: 2026-12-03 00:00:00 +0000
---

A Google Maps share link is great for sending directions to someone. It’s less useful when you want to load the same route onto a watch or bike computer. [GPXify](https://gpxify.pages.dev/) takes a directions link and turns it into a GPX file.

## Keeping the original route

The useful part of the link is the route geometry in the Google Maps directions preview. GPXify resolves the share link, reads that geometry, and writes the points to GPX in order. If Google Maps returns several routes, the site lets you preview them and choose which one to download.

That also sets a limit: if Google Maps doesn’t expose usable geometry for the link, GPXify returns an error. Connecting waypoints with straight lines would produce a file, but it could cut across corners or take you off the road.

## Adding elevation

GPXify samples [Mapzen’s public terrain tiles](https://registry.opendata.aws/terrain-tiles/) for each track point. That adds elevation without moving any points. It’s an estimate of the terrain beneath the track, so it can differ from the road height on bridges or in tunnels.
