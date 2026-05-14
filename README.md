Simple Multiplayer FPS Game

A lightweight cross-platform multiplayer FPS game built entirely using GitHub Codespaces for cloud-based development.
Target platforms are Android and Linux only.


---

Overview

This project is designed to:

Run on low and mid-range Android devices

Support Linux desktop gameplay

Use cloud development through GitHub Codespaces

Avoid requiring a powerful local PC

Be easy to extend and customize



---

Development Environment

Built using:

GitHub Codespaces

GitHub

Godot Engine

Android SDK



---

Features

Multiplayer networking

FPS movement system

Shooting and damage

Respawn system

Android touch controls

Linux keyboard/mouse support

Dedicated Linux server support

Lightweight graphics

LAN and online multiplayer



---

Preview


---

Why GitHub Codespaces?

Using Codespaces allows you to:

Develop from Android, tablet, or low-end hardware

Access a full Linux development environment in the cloud

Use VS Code in browser

Install tools without affecting your device

Sync everything with GitHub automatically



---

Recommended Engine

Godot 4

Best option because:

Lightweight

Open-source

Linux-friendly

Easy Android export

Works well in cloud workflows

Small project size



---

Repository Structure

simple-multiplayer-fps/
│
├── client/
│   ├── player/
│   ├── weapons/
│   ├── maps/
│   ├── ui/
│   └── android_controls/
│
├── server/
│   ├── networking/
│   ├── lobby/
│   └── dedicated_server/
│
├── assets/
│   ├── models/
│   ├── textures/
│   ├── sounds/
│   └── animations/
│
├── .devcontainer/
│   ├── devcontainer.json
│   └── Dockerfile
│
└── README.md


---

Setting Up GitHub Codespaces

1. Create Repository

Create a GitHub repository:

simple-multiplayer-fps


---

2. Add Dev Container

Create:

.devcontainer/devcontainer.json

Example:

{
  "name": "Godot FPS Dev",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {},
  "postCreateCommand": "sudo apt update && sudo apt install -y wget unzip"
}


---

3. Open in Codespaces

On GitHub:

Code → Codespaces → Create codespace


---

Installing Godot in Codespaces

Inside terminal:

wget https://downloads.tuxfamily.org/godotengine/4.2.2/Godot_v4.2.2-stable_linux.x86_64.zip

unzip Godot_v4.2.2-stable_linux.x86_64.zip

chmod +x Godot_v4.2.2-stable_linux.x86_64


---

Running Godot

./Godot_v4.2.2-stable_linux.x86_64

You can use:

Browser-based desktop

X11 forwarding

Local Godot editor connection



---

Multiplayer Architecture

Recommended Setup

Android/Linux Clients
        │
        ▼
Dedicated Linux Server
        │
   ENet Networking


---

Networking

Recommended: ENet

Why:

Fast UDP networking

Low latency

Built into Godot

Good for FPS games



---

Android Export

Install Android Templates

Inside Godot:

Editor → Manage Export Templates


---

Configure Android SDK

Set paths for:

SDK

JDK

Build-tools



---

Linux Export

Project → Export → Linux/X11


---

Controls

Android

Action	Input

Move	Virtual joystick
Aim	Touch drag
Shoot	Fire button
Reload	Reload button


Linux

Action	Key

Move	WASD
Jump	Space
Shoot	Left Mouse
Reload	R



---

Performance Goals

Platform	Target

Android Low-end	30 FPS
Android Mid-range	60 FPS
Linux Desktop	60+ FPS



---

Future Improvements

Matchmaking

Voice chat

Weapon system

Team modes

Dedicated servers

Anti-cheat

Mobile gyro aiming



---

Useful Resources

Godot Docs

GitHub Codespaces Docs

Android Developer Docs



---

License

MIT License

Free to use and modify.


---

Notes

This project is optimized for:

Cloud development

Open-source tooling

Mobile-first FPS gameplay

Linux server hosting

Small project size

Fast iteration cycles