# Factory Sim SAP ECC Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **SAP ECC 6.0**
simulator (`sap-ecc`), which is [Part 1, Factory Sim SAP ECC](https://marketplace.fuuz.com/apps/factory-sim-sap-ecc) and runs in Docker on your own computer.

SAP ECC 6.0 with real BAPI and RFC interfaces and persistent data. ERP integration over BAPIs: orders, confirmations, goods movements.

The package adds 1 device and 21 data flows to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim SAP ECC](https://marketplace.fuuz.com/apps/factory-sim-sap-ecc): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim SAP ECC@0.4.0.fuuz](Plant%20Sim%20SAP%20ECC@0.4.0.fuuz) from this repo.
5. Run its flows from **Data Flows** (its sample suite checks every call), or call them from your own flows, screens or the API. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: sims: SAP ECC 6.0 EC1/100 (RFC over SOAP, HTTP Client)
- Data flows: simsSapEccSoapCall, simsSapEccSoapOrderList, simsSapEccSoapOrderDetail, simsSapEccSoapStock, simsSapEccSoapConfirm, simsSapEccSoapGoodsReceipt, simsSapEccSampleP01OrderList, simsSapEccSampleP02OrderDetail, simsSapEccSampleP03MaterialDetail, simsSapEccSampleP04Stock, simsSapEccSampleP05ConfirmTestRun, simsSapEccSampleP06Confirm, simsSapEccSampleP07GoodsReceipt, simsSapEccSampleN01OrderNotFound, simsSapEccSampleN02ConfirmNotReleased, simsSapEccSampleN03UnknownFunction, simsSapEccSampleN04UnknownTable, simsSapEccSampleN05ValueTooLong, simsSapEccSampleN06MissingParameter, simsSapEccSampleN07GoodsReceiptNoOrder, simsSapEccSampleSuite

Version 0.4.0. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
