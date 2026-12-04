# Course builder: plugin + MCP server

Built for a course author to make her courses far easier to use. It pulls course content from GetCourse and other sources and rebuilds it into a local system with a new structure and UI. Packaged as a plugin, plus an MCP server.

## Problem

Course content spread across a hosted platform and other sources is hard to use as it is. The goal was to make the author's courses far easier to use.

## Key decisions

- **Rebuild, don't work around.** The content is moved out of GetCourse and other sources into a local system with a new structure and UI, instead of being patched inside the platform.
- **Packaged for reuse.** Shipped as a plugin, plus an MCP server, rather than as a one-off script.

## Results

Built for and used on another course author's courses.
