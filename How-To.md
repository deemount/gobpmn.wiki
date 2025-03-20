As gobpmn is under development and therefore subject to an ongoing process of many changes, this “how to” page will focus on installation and execution. Furthermore, special features in the codebase and the idea behind it will be described step by step.

## Installation

If you decide to install this repository on your local environment, you will a) not receive a finished product for use and b) possibly be confronted with the fact that this repository in its current state could have a completely different one tomorrow. 

With the installation, you are immersed in my idea of creating process structures on a completely different level with minimal technical effort. This naturally leads to questions that I asked myself during development and which I will also answer here.

You can fork the repository and then clone it on your computer, or clone or download it immediately and execute it at a suitable location. 

I have already described the correct command for executing an example in the README. Just for the sake of completeness, I will briefly mention the command for execution here - after you have installed the repository

```bash
go run cmd/renting_process/main.go
```
or

```bash
go run cmd/simple_process/main.go
```

## Setup

In its current state, there is currently nothing to consider after installation. No .yaml or .env has any influence on the application so far.

## Features

As of March 19, 2025, I am still testing a lot with Saxon and have decided to continue experimenting with the simplest version via homebrew, which can be installed very quickly for my needs and without having to make any further settings.

The prerequisite for a successful installation of Saxon is the existing package manager Homebrew

[Homebrew](https://brew.sh/)

After the installation (if not already present), simply enter this command in your terminal and run it.

```bash
brew install saxon
```

After installing the XSL Transformer, you can execute the following command via the command line:

```bash
go run cmd/saxon/main.go
```

This example is about transforming a BPMN file into an XML Metadata Interchange Format, which works quite well. I don't yet know what I will ultimately do with it. The challenge in the implementation was clearly to adapt the BPMN20-ToXMI.xslt file to be executable according to Saxon's current processor so that a successful transformation can be carried out. I succeeded in doing this. Both .xslt files (the old and new versions are marked accordingly) are located in the /assets/xslt subdirectory.

