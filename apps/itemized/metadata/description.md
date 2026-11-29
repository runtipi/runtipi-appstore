# Itemized

Self-hosted household inventory management, expiration tracking, barcode scanning, push notifications, and universal QR label printing.

## Features

- **Inventory and expiration tracking**: Track stock quantities, Due Soon and Overdue alerts, rolling-average due dates, one-tap quick-consume, and bulk actions.
- **Locations and categories**: Organize storage areas and product categories in nested trees, mark freezers, and print location QR labels.
- **Barcode scanning and workflows**: Use your phone camera, native QR quick actions, or a USB/Bluetooth scanner to Purchase, Consume, Open, Transfer, and Audit stock.
- **Shopping list and minimum stock**: Surface low-stock items automatically, pin products manually, and auto-clear them when restocked.
- **Label printing and visual label designer**: Print scannable QR labels to Zebra, Brother QL, TSPL, CUPS/IPP, or local browser printers.
- **UPC lookup and AI classification**: Automatically look up unknown retail barcodes via OpenFoodFacts and optionally normalize names with an LLM.
- **Household accounts, OIDC SSO, and Home Assistant**: Multi-user households, Admin/Member roles, OIDC SSO, daily PWA push digests, and Personal API Tokens.

> **Note**: Modern mobile browsers require HTTPS to access the phone camera for live barcode scanning. Expose Itemized over HTTPS via Runtipi's reverse proxy and set your **Base URL** in **Settings → General**.
