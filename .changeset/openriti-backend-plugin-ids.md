---
'@openchoreo/backstage-plugin': minor
'@openchoreo/backstage-plugin-backend': minor
'@openchoreo/backstage-plugin-openchoreo-ci': minor
'@openchoreo/backstage-plugin-openchoreo-ci-backend': minor
'@openchoreo/backstage-plugin-openchoreo-observability': minor
'@openchoreo/backstage-plugin-openchoreo-observability-backend': minor
'@openchoreo/backstage-plugin-openchoreo-portal-assistant': minor
'@openchoreo/backstage-plugin-openchoreo-portal-assistant-backend': minor
'@openchoreo/backstage-plugin-openchoreo-workflows': minor
'@openchoreo/backstage-plugin-openchoreo-workflows-backend': minor
'@openchoreo/backstage-plugin-permission-backend-module-openchoreo-policy': minor
'@openchoreo/backstage-plugin-react': minor
---

Rename the backend plugin IDs to match the OpenRiti control plane chart, which routes the portal's long-running requests by these paths. The backends now mount at `/api/openriti`, `/api/openriti-observability-backend`, `/api/openriti-portal-assistant-backend`, `/api/openriti-ci-backend` and `/api/openriti-workflows-backend` instead of `/api/openchoreo*`.

Update all these packages together, since the frontend plugins look the backends up by their new IDs. If your own code calls a backend by its path or through `discoveryApi.getBaseUrl('openchoreo…')`, use the new IDs. Frontend plugin IDs, extension IDs and permission names don't change.
