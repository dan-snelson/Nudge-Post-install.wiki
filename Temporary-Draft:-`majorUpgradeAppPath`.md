#### `majorUpgradeAppPath` - Type: String, Default Value: "", Required: No
**v1.1.2 and higher only**

The full path to a standalone macOS installer for a major upgrade. Without this key, Nudge cannot enforce upgrades from macOS Big Sur to macOS Monterey (and other major upgrade permutations).

##### Real-world Examples

| No. | Desired<br/>Behavior | macOS Account Type | [`userInterface : actionButtonPath`](https://github.com/macadmins/nudge/wiki/userInterface#actionbuttonpath---type-string-default-value-) | [`optionalFeatures : attemptToFetchMajorUpgrade`](https://github.com/macadmins/nudge/wiki/optionalFeatures#attempttofetchmajorupgrade---type-boolean-default-value-true-required-no) | [`osVersionRequirements : majorUpgradeAppPath`](https://github.com/macadmins/nudge/wiki/osVersionRequirements#majorupgradeapppath---type-string-default-value--required-no) |
|---|---|---|---|---|---|
| 1 | Execute custom [Munki Self Service](https://github.com/munki/munki/wiki/Munki-Links) or [Jamf Self Service](https://docs.jamf.com/10.30.0/jamf-pro/administrator-guide/Jamf_Self_Service_for_macOS_URL_Schemes.html) policy  | Administrator<br/><br/>Standard User | Munki:<br/>`"actionButtonPath": "munki://updates",`<br/><br/>Jamf Pro:<br/>`"actionButtonPath": "jamfselfservice://content?entity=policy&id=1&action=execute",` | Ignored due to `actionButtonPath` | Ignored due to `actionButtonPath` |
| 2 | Launch pre-cached macOS standalone installer  | Administrator  | Not included / Removed  | `false` | `/Applications/Install macOS Monterey.app` |
| 3 | Cache and launch macOS standalone installer  | Administrator | Not included / Removed | `true` | `/Applications/Install macOS Monterey.app` | 

###### Notes

For [Mac computers with Apple silicon](https://support.apple.com/en-us/HT211814), the user must be a [Volume Owner](https://support.apple.com/guide/deployment/use-secure-and-bootstrap-tokens-dep24dbdcf9e/web#dep409564e88). (See also: [Schedule an OS Update](https://developer.apple.com/documentation/devicemanagement/schedule_an_os_update))

1. When using [`userInterface : actionButtonPath`](/userInterface#actionbuttonpath---type-string-default-value-), you will lose the dynamic capability for updateDevice supporting minor / major upgrades, so it will be up to your separate tool to handle this logic.
2. Requires a major macOS installer to be pre-cached and for the user to have local administrative rights
3. Leverages `softwareupdate --fetch-full-installer` to download the macOS standalone installer and requires the user to have local administrative rights