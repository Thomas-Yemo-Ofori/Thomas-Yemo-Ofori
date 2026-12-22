# Thomas Yemo Ofori

**DevOps and Cloud Engineer**

I build cloud infrastructure on AWS with Terraform, package applications with Docker and
Kubernetes, and automate delivery with CI/CD pipelines.

[Email](mailto:thomasofori74@gmail.com) · [Medium](https://medium.com/@thomasofori74)

## Tools

<table>
  <tr>
    <td><b>Cloud</b></td>
    <td>
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/amazonwebservices/amazonwebservices-plain-wordmark.svg" alt="" width="28" height="28" align="absmiddle" /> AWS&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/azure/azure-original.svg" alt="" width="28" height="28" align="absmiddle" /> Azure&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/googlecloud/googlecloud-original.svg" alt="" width="28" height="28" align="absmiddle" /> Google Cloud&nbsp;&nbsp;&nbsp;
    </td>
  </tr>
  <tr>
    <td><b>Infrastructure as code</b></td>
    <td>
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/terraform/terraform-original.svg" alt="" width="28" height="28" align="absmiddle" /> Terraform&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/ansible/ansible-original.svg" alt="" width="28" height="28" align="absmiddle" /> Ansible&nbsp;&nbsp;&nbsp;
    </td>
  </tr>
  <tr>
    <td><b>Containers</b></td>
    <td>
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/docker/docker-original.svg" alt="" width="28" height="28" align="absmiddle" /> Docker&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/kubernetes/kubernetes-original.svg" alt="" width="28" height="28" align="absmiddle" /> Kubernetes&nbsp;&nbsp;&nbsp;
    </td>
  </tr>
  <tr>
    <td><b>CI/CD and code quality</b></td>
    <td>
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/githubactions/githubactions-original.svg" alt="" width="28" height="28" align="absmiddle" /> GitHub Actions&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/jenkins/jenkins-original.svg" alt="" width="28" height="28" align="absmiddle" /> Jenkins&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/sonarqube/sonarqube-original.svg" alt="" width="28" height="28" align="absmiddle" /> SonarQube&nbsp;&nbsp;&nbsp;
    </td>
  </tr>
  <tr>
    <td><b>Monitoring and logging</b></td>
    <td>
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/prometheus/prometheus-original.svg" alt="" width="28" height="28" align="absmiddle" /> Prometheus&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/grafana/grafana-original.svg" alt="" width="28" height="28" align="absmiddle" /> Grafana&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/kibana/kibana-original.svg" alt="" width="28" height="28" align="absmiddle" /> Kibana&nbsp;&nbsp;&nbsp;
    </td>
  </tr>
  <tr>
    <td><b>Systems and scripting</b></td>
    <td>
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/linux/linux-original.svg" alt="" width="28" height="28" align="absmiddle" /> Linux&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/bash/bash-original.svg" alt="" width="28" height="28" align="absmiddle" /> Bash&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/python/python-original.svg" alt="" width="28" height="28" align="absmiddle" /> Python&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/git/git-original.svg" alt="" width="28" height="28" align="absmiddle" /> Git&nbsp;&nbsp;&nbsp;
    </td>
  </tr>
  <tr>
    <td><b>Web and data</b></td>
    <td>
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/nginx/nginx-original.svg" alt="" width="28" height="28" align="absmiddle" /> Nginx&nbsp;&nbsp;&nbsp;
      <img src="https://raw.githubusercontent.com/devicons/devicon/v2.16.0/icons/mysql/mysql-original.svg" alt="" width="28" height="28" align="absmiddle" /> MySQL&nbsp;&nbsp;&nbsp;
    </td>
  </tr>
</table>

## Projects

### [Three-tier architecture on AWS](https://github.com/Thomas-Yemo-Ofori/Three_Tier_Architecture)

Web, application and database tiers across two availability zones, written in Terraform.

- Public and private subnets, with a NAT gateway in each zone
- Auto scaling groups behind load balancers for the web and application tiers
- Encrypted RDS MySQL with no public access, and a bastion host for admin access
- GitHub Actions pipeline that gets its AWS access through an assumed role

`Terraform` `AWS` `GitHub Actions`

### AI code security agent

Reviews pull requests for vulnerabilities. Semgrep, Trivy and Gitleaks scan the code, then an
LLM ranks the findings, marks likely false positives and suggests fixes. Reports go to the pull
request, Slack and email. Private repository, walkthrough on request.

`Python` `FastAPI` `Docker` `Kubernetes` `Terraform`

### Tro-tro tracker (in development)

Live vehicle tracking and arrival times for Ghana's minibus network, using GPS trackers fitted
to the vehicles and a backend designed for AWS. Private repository.

`Python` `Redis` `PostgreSQL` `Kubernetes` `Terraform`
