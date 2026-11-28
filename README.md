# devops-lab-3

ENSP461 - DevOps and Automation, Lab 3: Monitoring, Logging & DevSecOps.

The Flask application is now managed with Ansible and Terraform, monitored with
Prometheus/Grafana, its logs centralized with the ELK stack, and secured through
scanning gates in the Jenkins CI/CD pipeline. Feature flags, load testing and
Selenium browser tests complete the workflow.

## Structure
- app/           - Flask application v3.0.0 (/metrics, /beta feature flag, file logging)
- tests/         - pytest unit tests + selenium browser test
- ansible/       - inventory (localhost + docker node) and playbook
- terraform/     - docker provider IaC (init/plan/apply, scalable replicas)
- monitoring/    - prometheus.yml, grafana provisioning, docker-compose (app+prometheus+grafana)
- logging/       - elasticsearch + logstash + kibana compose, logstash pipeline
- security/      - devsecops Jenkinsfile (pip-audit, bandit, trivy)
- docs/          - command logs, screenshots and observations
- reports/       - final lab report PDFs
