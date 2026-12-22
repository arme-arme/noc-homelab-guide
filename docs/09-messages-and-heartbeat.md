# 9. Messages and heartbeat

[Back to overview](../README.md) · This happens in the **browser** and on the **phone**. It needs version 0.9.0 of the dashboard, and monitoring from [step 8](08-first-scan-and-monitoring.md) switched on.

There are two different problems, and each needs its own answer:

| What fails | Who can tell you |
|---|---|
| A device or a service at home | The dashboard, with a message through ntfy |
| The router, the internet connection or the server | Only something outside your home. The dashboard can't send anything then |

## Messages on the phone

[ntfy](https://ntfy.sh) is an app that shows messages sent to a *topic*. The dashboard sends to the topic, and the phone listens to it.

1. Make up a **long, random** topic name, for example with a password generator.
2. Install the ntfy app on the phone and subscribe to that topic.
3. In the dashboard, open **Alerts**, then **Set up alerts**, then **Add ntfy**.
4. Enter the server and the topic. `https://ntfy.sh` is the free public one.
5. Under **Send**, keep **Warnings and critical alerts**, and choose **Add ntfy**.
6. Check that the channel is now **listed under Notifications** and shows **On**. If the list is empty, nothing was saved, and no message will ever be sent.
7. Choose **Send test** next to it. The message has to arrive **on the phone**. The dashboard can only see that the ntfy server accepted it.

**The topic is a password.** On the public server, everybody who knows it can read the messages and send false ones. Don't put it in a repository, a screenshot or a chat. The dashboard stores it encrypted and never shows it again.

The messages contain names and addresses of devices, and the ntfy server can see them. If that bothers you, run your own ntfy server.

### Which devices send a message

With the rules the dashboard starts with, a device that goes offline raises an alert only if **I know and trust this device** is switched on for it, and only after 5 minutes. Otherwise every phone that leaves the house would send a message. So open the devices that matter, and check that switch. The router and the services have rules of their own.

An alert on the dashboard's page isn't proof of a message. To test all of it, switch off a trusted device you can do without, and wait for the message on the phone.

### What went wrong on my server

A device went offline and the dashboard raised an alert, but my phone stayed silent. No topic had been saved in the dashboard, so it had nowhere to send the message. That is why step 6 above looks at the list first.

## Heartbeat

The dashboard calls an address outside your home every minute. When the calls stop, the service behind it warns you. It is the silence that raises the alarm, so it also works if the server has no power.

I use [Healthchecks.io](https://healthchecks.io), but any similar service works.

1. Create an account there and add a check.
2. Set the period to **1 minute** and the grace time to **5 minutes**. A restart or an update then doesn't raise an alarm.
3. Choose how it should warn you. It must not depend on anything at home. Email or an app on a phone with mobile data is fine. Send a test from there too, and check that it arrives.
4. Copy the ping address of the check.
5. In the dashboard, in **Set up alerts**, find **Heartbeat**. Paste the address into **Address to call** and choose **Save heartbeat**.

You should see `Saved. The first call worked.`, and the check at the other service should turn green. The address contains a key, so treat it like the topic.

**When you switch the server off on purpose for longer,** pause the check first.

## Mark the router

Open the router under **Devices**, edit it, and switch on **This is my router**. This does two things:

- A failure of the router becomes a critical alert.
- While it is offline, there are no messages about all the other devices. One cause, one message.

The message about the router can usually only be sent once the connection is back, because it needs that connection. During the failure, it is the heartbeat that warns you.

## What a failure looks like

| Failure | What to expect |
|---|---|
| One device or service | A message after the failed checks and the waiting time of its rule. For a device, only if it is trusted |
| Router or internet | A warning from the heartbeat service after about 6 minutes. The dashboard's own messages follow when the connection is back |
| Server without power | A warning from the heartbeat service after about 6 minutes, and nothing from the dashboard |

The first row was tested with a container that was shut down. For the heartbeat, only the dashboard's backend was stopped, and the warning reached my phone. The rest follows from how it is built: the router and the whole server haven't been switched off to try it.

Next: [10. Connect Proxmox, read-only](10-connect-proxmox.md)
