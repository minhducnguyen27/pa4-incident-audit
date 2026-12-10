##Fault 1: Read the comment line
Symptom: Python raise error when read the log
Cause: The program read the comment line.
Fix: Add a new condition to skip the comment line in the funtion read_log in file linkwatch.py
Prevent: Create test file and run pytest

##Fault 2: Incorrent ouput
Symptom: The return value is incorrect. The correct expected value is percentage
Cause: Missing mulitply 100.0.
Fix: Put mulitple 100.0 in the formula
Prevent: Create test file and run pytest


##Fault 3: Unsorted list
Symptom: The actual ouput is different than the expected output. 
Cause: The list is not stored
Fix: sort the list use builtin function sort() in file linkwatch.py 
Prevent: Create test file and run pytest


##Fault 4: Dockerfile syntax error
Symptom: Cannot deploy Swarm stack file, and receive an error message
Cause: Syntax error
Fix: Correct the syntax in the file compose.yaml
Prevent: Validate compose.yaml with docker compose config



##Fault 5: Containers unreachable when running Anisible playbook
Symptom: Error message:"unreachable=1"
Cause: The container is not running in the background
Fix: add create container component in the compose.yaml
Prevent: Document the exact order in README.md


##Fault 6: Ansible playbook crash 
Symptom: Ansible crash before able to perform first task
Cause: The container starts without python installed. So Gathering Facts cannot do the check the container, then playbook crash 
Fix: Adding a task install the python if contain does not have python. Edit the file site.yml
Prevent: Document the steps to check before running Anisible in README.md



##Fault 7: Handler crash Anisible playbook
Symptom: Error output "failed =1" on both container and "msg": "non-zero return code" with "rc": -15
Cause: pkill terminate the shell command because the shell also contain "server.py" inside its command text
Fix: Rewrite the code to kill the process based ID not its name, and in "site.yml" file
Prevent: Setup CI pipeline



##Fault 8: CI pipeline false negative 
Symptom: The file is broken, but the CI pipeline still let it pass
Cause: This code "pytest -q || true " will make all results pass due to "|| true"
Fix: Delete "|| true" in file ci.yml
Prevent: Requiring pull requests with passing CI status checks and code review before changes can merge into