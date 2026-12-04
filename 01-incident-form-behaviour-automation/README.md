# Incident Form Behavior Automation

This project contains ServiceNow UI Policies and Client Script examples that improve Incident form behavior and guide users before submission.

## Focus Areas

- UI Policies
- onChange Client Scripts
- onSubmit Client Scripts
- g_form.setValue()
- g_form.getValue()
- g_form.addInfoMessage()
- g_form.addErrorMessage()
- g_form.showFieldMsg()
- Field clearing logic
- Form validation

## Scripts Included

- Priority Critical → Assignment Group Mandatory
- Category Network → Impact and Urgency High
- Category Hardware → Subcategory Mandatory
- Short Description Contains Urgent → Priority Critical
- Assignment Group Cleared → Assigned To Cleared
- onSubmit Critical Incident Description Validation

## Purpose

The goal of this project is to demonstrate production-style ServiceNow form behavior automation using Ui Policies And Client Scripts on the Incident table.