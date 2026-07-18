# Jellyfin Docker Setup

This repository contains a Docker Compose configuration for running Jellyfin media server.

## Services

- **Jellyfin**: Media server for streaming videos, music, and photos

## Volumes

- `./jellyfin-config`: Configuration files
- `./jellyfin-cache`: Cache files
- `./media`: Media files (mounted as read-only)

## Ports

- `8096`: HTTP interface
- `8920`: HTTPS interface
- `7359`: Service discovery (UDP)
- `1900`: DLNA (UDP)

## Environment Variables

- `JELLYFIN_PublishedServerUrl`: The URL where the server can be accessed
- `JELLYFIN_DATA_DIR`: Directory for data files

## Usage

1. Clone this repository
2. Run `docker-compose up -d`
3. Access Jellyfin at `http://localhost:8096`
