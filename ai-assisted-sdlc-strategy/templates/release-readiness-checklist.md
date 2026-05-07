# Release Readiness Checklist

## Release Candidate

- Release/version:
- Source branch:
- Artifact/version:
- Release owner:
- Deployment window:

## Required Gates

- [ ] PR validation passed
- [ ] Unit tests passed
- [ ] SonarQube quality gate passed
- [ ] Snyk CI gate passed
- [ ] Secret scanning passed
- [ ] IaC scanning passed
- [ ] Dev deployment passed
- [ ] Integration tests passed
- [ ] QA functional regression passed
- [ ] E2E regression passed
- [ ] Security validation passed
- [ ] Performance validation passed or approved exception documented
- [ ] No open Sev1/Sev2 defects
- [ ] Approved exceptions documented with owner and expiry

## Promotion To Main

- [ ] Release notes prepared
- [ ] Change record prepared if required
- [ ] Required approvals captured
- [ ] Rollback plan documented
- [ ] Monitoring dashboards ready
- [ ] On-call/support owner identified

## Prod-Staging

- [ ] Same artifact deployed to prod-staging
- [ ] Smoke tests passed
- [ ] Configuration verified
- [ ] No critical alarms

## Production

- [ ] Final approval captured
- [ ] Production deployment completed
- [ ] Post-deploy smoke tests passed
- [ ] Logs/metrics checked
- [ ] Hypercare window completed
- [ ] Release closed or rollback/hotfix initiated

