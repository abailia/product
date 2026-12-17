[abailia](../README.md) / [Help Center](README.md) / Connected health

# Connect a health source and check imported records

You can use abailia without a health connection. If you connect a source, abailia can read the supported records you allow and keep local copies. Changes you make in abailia do not update the original health record.

[iPhone](#connect-apple-health-on-iphone) · [Android](#connect-health-connect-on-android) · [Samsung Health files](#import-a-samsung-health-export) · [Missing records](#find-a-missing-record) · [Duplicates](#check-an-apparent-duplicate) · [Stop imports](#stop-updates-or-remove-imported-copies)

## Connect a source

From **My Day**, tap the sliders in the upper right and choose **Connected health**. On a first connection, choose **Connect a device**. After a connection has been made, **Connect and review profile** lets you revisit the details. Check the source, date, value and units before accepting any proposed profile changes.

### Connect Apple Health on iPhone

1. Tap **Connect a device** and review the categories offered by iPhone. Allow the records you want abailia to read.
2. Return to **Connected health** and check the import report. Select a category to see its records.
3. To review the access later, tap **Apple Health access** and follow the instructions on the phone. After changing access, return to abailia and use **Sync now**.

<p><img src="../guide/images/screens/apple.png" width="354" alt="Connected health on iPhone with Connect and review profile, Sync now, Update when app opens and Apple Health access."></p>

*This example shows an existing connection. Use Apple Health access for permissions and Sync now for a new read.*

### Connect Health Connect on Android

1. Check that the app or device recording your data is sharing that category with Health Connect.
2. In **Connected health**, choose **Connect a device**. Allow abailia to read the categories you want to import.
3. To review access later, tap **Manage Health Connect permissions**. Return to abailia, choose **Sync now** and inspect the category in the report.

<p><img src="../guide/images/screens/android.png" width="354" alt="Connected health on Android with Manage Health Connect permissions beneath the automatic update switch."></p>

*A record must reach Health Connect from its original source before abailia can read it through this connection.*

### Import a Samsung Health export

On supported Android devices, an export provides a copy of the records available when the file was created.

1. In Samsung Health, open **Settings → Download personal data → Download**. Follow the prompts to finish the export.
2. In abailia, open **Settings → Connected health**. Choose **Import Samsung Health export** and select the downloaded folder.
3. Check the Samsung Health report. For records created after that export, create and import a new export. **Sync now** refreshes a connected source and cannot add later records to an existing file.

## Find a missing record

| Where the record is missing | What to check |
| --- | --- |
| Original health app | Verify the date, unit and source device there first. abailia cannot import a measurement absent from the source. |
| Import report | Check that the category is supported and shared. Refresh the connection or import a newer file. Open the category and use **Show older records** for earlier dates. |
| **View health metrics** | Compare the matching records in each source report. The combined view can consolidate matching measurements. |
| **Personal details** | Check the profile separately. A refresh preserves manual edits. Review the intended value before saving a profile correction. |

## Check an apparent duplicate

A weight measurement may appear once in a source report and once in a second import report. Open **View health metrics** to see the combined result. Under **Settings → Health duplicate check**, tap **Check now** when available. Wait until imports finish, then read the last check time and the number of duplicates combined.

If the same measurement still appears twice in the combined view, [report the source types and steps](contact.md#report-a-problem). You can describe the behavior without disclosing the measurement or sending an export.

## Stop updates or remove imported copies

| Your goal | Action and effect |
| --- | --- |
| Pause automatic refresh | Turn off **Update when app opens**. The existing local records remain. |
| Change future access | Adjust permissions in Apple Health or Health Connect. Previously imported copies remain until removed separately. |
| Clear the local import | Choose **Remove imported records**, review the warning, then select **Remove records**. This clears the local import archive, imported metrics and calendar marks, and turns off updates. |

The removal action leaves manual journal entries and the source’s original records intact. Check any measurements already saved in **Personal details** separately.

## References

[abailia Privacy Policy](../about/privacy-policy.md) · [Apple Support on managing Health data](https://support.apple.com/en-us/108779) · [Android Help on setting up Health Connect](https://support.google.com/android/answer/12201227?hl=en)

---

[All help topics](README.md) · [Product Guide](../guide/README.md) · [Contact support](../help-center/contact.md)
