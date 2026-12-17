[Home](../README.md) / [Help Center](README.md) / Connected health

# Connect and manage health records

Health import is optional. You can enter details manually and connect later. abailia reads supported records with permission and keeps imported copies on your device. It does not write changes back to the original source.

## Connect a source

Open **Settings → Connected health**. Choose **Connect a device** or **Connect and review profile**. Review the categories offered by your device. Grant access only to the records you want to use. Check the imported details before saving them to your profile.

| Source | How to check access |
| --- | --- |
| Apple Health on iPhone | Use **Apple Health access** and check the categories shared with abailia in Health. |
| Health Connect on Android | Use **Manage Health Connect permissions**. Check that your source app has provided the data and that abailia has permission to read it. |
| Samsung Health export on supported Android devices | In Samsung Health, open **Settings → Download personal data → Download**. In abailia, select **Import Samsung Health export** and choose the downloaded folder. File imports are snapshots. A later import requires a new export. |

## A measurement is missing or duplicated

1. Check that the original source contains the expected date, quantity, and unit. Verify the record type is one of those shared.
2. For a connected source, select **Sync now**. Open the import report and **View health metrics** if available. A file export does not refresh through Sync now.
3. If you imported the same measurement from more than one source, review the source records. Use the duplicate check in Settings when available.
4. Review **Personal details** separately. Refreshing source records preserves manual profile edits. Make any needed correction in the profile.

Do not send a health export to support. A description such as “one weight entry appeared twice after importing two sources” usually supplies enough context to start.

## Stop updates or remove imported copies

- **Pause automatic updates.** Turn off **Update when app opens** in Connected health.
- **Change permission.** Use Apple Health or Health Connect to revise what abailia can read. Revoking access does not itself remove previously imported copies.
- **Remove the local import.** Choose **Remove imported records** and review the confirmation before selecting **Remove records**. This clears the local import and turns off updates. Original source data and manual journal entries remain. Check previously saved profile fields separately.

[Privacy Policy](../about/privacy-policy.md) · [Account and deletion](account.md) · [Contact support](contact.md)

## Platform references

- [Apple Support · Manage Health data](https://support.apple.com/en-us/108779)
- [Android Help · Get started with Health Connect](https://support.google.com/android/answer/12201227?hl=en)
