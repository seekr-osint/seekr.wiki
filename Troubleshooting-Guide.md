# Troubleshooting Guide

## Introduction
This guide lists all known issues and their solutions. If you're encountering errors or unexpected behavior, follow this guide. If it doesn't resolve your problem, feel free to create a new Issue and we'll be happy to assist you.

- **Always make sure that you are using the newest release of seekr!**

## Issue: Why does my scroll bar look different?
**Description:**
- When using firefox all scroll-bars dont have any neomorphic css applied.

**Solution:**
- Use a chromium-based browser.

## Issue: Why does seekr not use port 80?
**Description:**
- Why does seekr not use port 80, therefore not need the port number in the URL?

**Solution:**
- We dont do that, because then seekr would require admin/root permissions.
- You can use the ```--port 80``` flag, when running seekr as admin/root to do that anyways