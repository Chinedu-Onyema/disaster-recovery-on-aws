# Designing an E-Commerce Infrastructure for Disaster Recovery on AWS

## INTRODUCTION

Disaster Recovery (DR) is the practice of restoring an application, its runtime dependencies, and its persistent data after an outage so the business satisfies its Recovery Time Objective (RTO) (maximum acceptable downtime) and Recovery Point Objective (RPO) (maximum acceptable data loss measured in time). 

In this hands-on module, an NGINX-backed e-commerce storefront—initially deployed in Europe (Ireland) eu-west-1 and reading live order records from /e-commerce-data/orders.txt via a symlink in /usr/share/nginx/html/orders.txt—is exercised across three failure scenarios: EC2 instance downtime, EBS data loss/corruption, and full AWS Region failure with failover to Europe (London) eu-west-2.

