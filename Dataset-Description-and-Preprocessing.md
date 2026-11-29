
# Dataset Description & Preprocessing

**Course:** CENG 407  
**Version:** 1.0  
**Date:** November 29, 2026  
**Status:** Initial Submission

## Overview

This document describes the synthetic traffic datasets, simulation scenarios, data generation methods, preprocessing procedures, augmentation strategies, and ethical considerations of the project.

## Dataset Development

| Dataset | Description |
|---|---|
| D1 | Initial accident and rule-based speed control prototype |
| D2 | Detailed corridor simulation with ramps and public transport |
| D3 | Primary bidirectional traffic simulation dataset |

## Primary Dataset (D3)

| Parameter | Reported Value |
|---|---|
| Study Area | Ankara Eskişehir Road |
| Corridor | Ümitköy–Söğütözü |
| Total Directional Length | 18.86 km |
| Road Segments | 38 |
| Simulation Runs | 106 |
| Main Scenario Runs | 70 |
| Parameter Sweep Runs | 36 |
| Logging Interval | 10 seconds |
| Vehicle Classes | 5 |
| Simulator | SUMO 1.28.0 |

## Simulation Scenarios

The project includes a broader simulation scenario catalogue covering categories 1.x–10.x.

The current primary dataset includes scenarios 1.1–1.7 and additional driver-behaviour experiments.

The remaining scenario categories will be implemented progressively.

## Data Preprocessing

- Road network preparation
- Traffic demand generation
- Warm-up period removal
- Temporal and spatial aggregation
- Unit conversion
- Data cleaning and validation
- Feature engineering
- Simulation-based data augmentation
- Planned seed-based dataset splitting
- Planned machine learning normalization

## Ethics and Privacy

The current traffic dataset is generated synthetically using SUMO and TraCI. No personal information or real-world vehicle identifiers are collected.

## Current Status

Dataset generation has been initiated. Raw-output verification, exploratory data analysis, and machine-learning-specific preprocessing remain ongoing.

## Full Document

[View Dataset Description & Preprocessing (PDF)](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-AI-Based-Dynamic-Traffic-Flow-and-Speed-Management-System/blob/main/Dataset_Description_and_Preprocessing.pdf)
