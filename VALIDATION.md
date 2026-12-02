# Validation status

Passed local static checks: YAML parsing, Jinja template rendering for all three inventory hosts, broker connection strings, sample healthy/degraded topic-output assertions, notebook schema and Python syntax.

Ansible is not installed in the artifact generation environment; `ansible-playbook --syntax-check` and deployment against real VMs were not run. Run the commands in README-DEPLOYMENT.md on your Linux host. The sample CLI-output checks do not constitute runtime integration testing.
