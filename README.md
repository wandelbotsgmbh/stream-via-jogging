# Stream Target via Jogging API

![kuka](./img/kuka.gif)

This setup demonstrates how to **stream Cartesian target positions** to a robot using the **Wandelbots NOVA Jogging API**. As the API currently does not support direct Cartesian target streaming, we utilize the jogging functionality to achieve this. By starting a motion state stream in parallel to the jogging session, we can derive target velocities and send them to the robot. This is done via a simple P-controller that adjusts the robot's TCP velocity based on the difference between the current position and the desired target.

This approach could easily be to joint level targets as well, by modifying the target generation and velocity calculation accordingly.

## Setup

1. Make sure you have a NOVA instance running with a (virtual!) motion group configured.
2. Configure the environment variables, eg in a `.env` file based on the `.env.template`.
3. Install dependencies:

```bash
uv sync
```

## Usage

The script starts all necessary connections and streams. It generates random Cartesian target positions within specified bounds. The jogging loop takes care of sending the appropriate TCP velocities to reach these targets.

To run the script, execute:

```bash
uv run run.py
```
