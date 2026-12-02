# Package management
- A package is a collection of files required to install and run software on a Linux system.
- For example, suppose you want to install Python on your Oracle Linux machine.
- Python installation may require:
  - Executable files.
  - Libraries.
  - Configuration files.
  - Documentation.
  - Dependencies required by Python.
- Instead of manually downloading and configuring every file, Linux provides package management tools.
- These tools help administrators:
  - Install software.
  - Remove software.
  - Update existing software.
  - Upgrade software.
  - Check installed packages.
  - Manage software dependencies.
  - Verify installed packages.
- Real-world example:
  - Imagine your company has a Linux server, and your manager asks you to install Nginx.
  - Instead of manually downloading all its files, you can execute: sudo dnf install nginx -y

## RPM Packager
- RPM stands for RPM Package Manager.
- It is the package format and low-level package management system commonly used in Red Hat-based Linux distributions.
- Examples of distributions using RPM packages:
  - Oracle Linux
  - Red Hat Enterprise Linux (RHEL)
  - Rocky Linux
  - AlmaLinux
  - Fedora
- sudo rpm -ivh nginx.rpm : It installs the package using the information contained in the RPM file.
- Limitation : RPM does not automatically resolve and download missing dependencies from repositories.
### Important RPM commands:
- Install a package: sudo rpm -ivh package.rpm
  - Options:
    - -i : Install
    - -v : Verbose output
    - -h : Display installation progress using hash marks.
- Upgrades a package: sudo rpm -Uvh package.rpm
- Update an existing package: sudo rpm -Fvh package.rpm
  - -F means freshen.
- Remove a package: sudo rpm -e nginx
  - -e means erase.
- Check whether a package is installed: rpm -q nginx
- List all installed packages: rpm -qa
  - -q: Query
  - -a: All installed packages
- Display package information
  - rpm -qi nginx
- List files installed by a package
  - rpm -ql nginx
- Find which package owns a particular file
  - rpm -qf /usr/bin/ls
- Verify a package
  - rpm -V nginx

## YUM - Yellowdog Updater, Modified
- It is a high-level package management tool used in older RHEL-based Linux distributions.
- Unlike RPM, YUM can automatically resolve package dependencies and download required packages from configured repositories.
- Important: YUM uses RPM packages internally. YUM does not replace RPM; it provides a higher-level way to manage RPM packages.
### What are repositories?
- A repository is a location where Linux software packages are stored.
- Think of it as an application store for Linux.
- A repository can contain:
  - Software packages.
  - Package metadata.
  - Package versions.
  - Dependency information.
  - Package signatures.
- YUM and DNF use repositories to find and download software.
### Important YUM commands
- Install package - sudo yum install nginx -y
- Remove package - sudo yum remove nginx -y
- Update all packages - sudo yum update -y
- Update one package - sudo yum update nginx
- Search package - yum search nginx
- Display package information - yum info nginx
- List installed packages - yum list installed
- List available packages - yum list available
- Check repositories - yum repolist
- Display package dependencies - yum deplist nginx
- Clear cached data - sudo yum clean all
- Display package history - yum history

## DNF - Dandified YUM
- It is the modern package manager used in newer Red Hat-based Linux distributions.
- Oracle Linux 8 supports DNF.
- DNF provides functionality similar to YUM, including:
  - Installing packages.
  - Removing packages.
  - Updating packages.
  - Resolving dependencies.
  - Managing repositories.
  - Searching for software.
  - Viewing transaction history.
- DNF was developed as the successor to YUM, with improvements to dependency resolution, performance, maintainability and package management architecture.

- Important for your interview:
  - YUM is the older package manager.
  - DNF is its modern successor.
  - Both manage RPM packages.
  - Oracle Linux 8 supports DNF.
  - On Oracle Linux 8, yum is generally a compatibility interface to DNF.

### Important DNF commands
- Install a package - sudo dnf install nginx -y
- Remove a package - sudo dnf remove nginx -y
- Update all packages - sudo dnf update -y
- Search for a package - sudo dnf search nginx
- Display package info - dnf info nginx
- List installed packages - dnf list installed
- List available packages - dnf list available
- Display enabled repositories - dnf repolist
- Display all repositories - dnf repolist all
- Display package history - dnf history
- Clear cached package data - sudo dnf clean all
- Display available updates - dnf check-update

## MAKE - Building Software from Source Code
- MAKE is not a package manager like RPM, YUM or DNF. It is a build automation tool.
- It is used to automate the process of building software, usually from source code.
- A computer cannot directly execute ordinary C source code. It must first be compiled into an executable program.
- This is where build tools such as make are useful.
- Compilation is the process of converting source code into machine-executable code.
- For C programs, a compiler such as GCC performs this conversion.
- For example, gcc hello.c -o hello
- This produces an executable called hello.
- Execute it: ./hello

### What is Make?
- Make reads instructions from a file generally named: Makefile
- The Makefile describes:
  - Which files need to be compiled.
  - Which commands should be executed.
  - Which dependencies exist between files.
  - How to create the final executable.
- Example:
  - Create a directory: mkdir make-demo
    - cd make-demo
  - Create a C file: vi hello.c
  - Add:
    - #include <stdio.h>
      int main()
      {
          printf("Hello from Make!\n");
          return 0;
      }
    - Save the file.
  - Now create a Makefile: vi Makefile
  - Add:
    - hello: hello.c
	    gcc hello.c -o hello
    - clean:
    	rm -f hello
- Important: The command lines inside a Makefile must begin with a TAB character, not spaces, unless the Makefile defines a different recipe prefix.
- Now execute: make

### Makefile syntax:
- target: dependencies
- TAB_SPACE command
- The command must start with a TAB character, not spaces.
- Target is nothing but what you want to build.
- Dependencies means files required to build the target.
- Command is the one should be executed.
