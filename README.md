# Mail Sender App

## Project overview

A Java Swing desktop app for composing an email and sending it through Gmail SMTP. The form takes sender credentials, recipient, subject, and message body, with an option to select an attachment.

## Architecture

| File | Role |
| --- | --- |
| [MAinFrame.java](MAinFrame.java) | Swing UI, attachment selection, JavaMail session and MIME message assembly, and SMTP send |
| [MAinFrame.form](MAinFrame.form) | NetBeans GUI builder definition |
| [build.xml](build.xml) | Ant wrapper for the NetBeans-generated build |

The send handler reads the form, opens a JavaMail session, assembles a MIME message with the body and optional attachment, and calls `Transport.send`.

### Message flow

```mermaid
flowchart TD
    Form["Swing compose form"] --> Send["Send handler"]
    Send --> Session["Authenticated JavaMail session"]
    Send --> Body["Message body and optional attachment"]
    Session --> Message["MIME message"]
    Body --> Message
    Message --> SMTP["Gmail SMTP"]
```

## Build status

The Ant file imports `nbproject/build-impl.xml`, which is absent from this checkout. A clean build requires restored NetBeans project metadata or a separate Java build configuration with the `javax.mail` dependencies.
