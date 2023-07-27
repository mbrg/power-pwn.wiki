```kql
let SessionsUsingPowerAppService=AADSignInEventsBeta 
    | where ResourceId == "475226c6-020e-4fb2-8a90-7a972cbfc1d4" // PowerApps Service
    | project SessionId
    | distinct SessionId;
AADSignInEventsBeta
| where // ignore an allow-list of msft-owned confidential apps that typically access Azure API Connections and PowerApps Service
    ApplicationId != "a8f7a65c-f5ba-4859-b2d6-df772c264e9d" // make.powerapps.com
    and ApplicationId != "6204c1d1-4712-4c46-a7d9-3ed63d992682" // Microsoft Flow Portal
    and ApplicationId != "7df0a125-d3be-4c96-aa54-591f83ff541c" // Microsoft Flow Service
    and ApplicationId != "386ce8c0-7421-48c9-a1df-2a532400339f" // Power Automate Desktop For Windows
    and ApplicationId != "3e62f81e-590b-425b-9531-cad6683656cf" // PowerApps - apps.powerapps.com
    and ApplicationId != "4e291c71-d680-4d0e-9640-0a3358e31177" // PowerApps
// session had the relevant permissions
| where ResourceId == "fe053c5f-3692-4f14-aef2-ee34fc081cae" // Azure API Connections to access data connections
| where LogonType == @"[""nonInteractiveUser""]" // FOCI token exchange shows as non-interactive
| join kind=leftsemi SessionsUsingPowerAppService on SessionId  // PowerApps Service to enumerate data connections
```