# Model-based predictive controllers (MPC Libraries for B&R Automation Studio 6

This repository contains Model Predictive Control (MPC) libraries based on the **Dynamic Matrix Control (DMC)** algorithm, designed specifically for **B&R Automation Studio 6**.

## Included Libraries

The project is divided into three separate libraries depending on the control system requirements:

* **`DMCsiso`** – **Single-Instance SISO** (Single-Input, Single-Output). Ideal for standalone control loops with one manipulated variable and one controlled variable.
* **`DMCsisoM`** – **Multi-Instance SISO**. Allows running multiple independent SISO DMC controllers simultaneously within a single project without memory or variable conflicts.
* **`MPCmimo`** – **Multi-Instance MIMO** (Multiple-Input, Multiple-Output). Designed for complex coupled multivariable systems, supporting multiple parallel MIMO MPC instances.

## Installation (B&R Automation Studio 6)

1. Go to the **[Releases](../../releases)** section on the right side of this page.
2. Download the desired library `.zip` package (`DMCsiso.zip`, `DMCsisoM.zip`, or `DMCmimoM.zip`).
3. Open your project in **B&R Automation Studio 6**.
4. Extract the downloaded *.zip archive.
5. In the Logical View, select Libraries and add Existing Library (Import Library) from toolbox.
6. Browse for library - Locate the library in a file on the computer.

## Requirements

* **B&R Automation Studio 6** (or newer)
