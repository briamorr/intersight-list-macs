# List Intersight managed mode server vNIC MAC addresses with Ansible

Ansible playbook that queries all vNICs (virtual Ethernet host interfaces) on a Cisco Intersight-managed server and prints each vNIC name with its MAC address.

## How it works

1. Prompts for a server name (exact match as it appears in Intersight)
2. Resolves the server name to an Intersight Moid via `compute/PhysicalSummaries`
3. Enumerates all vNICs on the server via `adapter/HostEthInterfaces`
4. Exits cleanly with an informational message if no vNICs are found
5. Prints each vNIC name and MAC address

## Requirements

- ansible-core >= 2.16
- Python >= 3.12
- `cisco.intersight` Ansible collection

```bash
ansible-galaxy collection install cisco.intersight
```

## Authentication

Generate an API key pair in the Intersight UI (**Settings → API Keys**), then export the credentials as environment variables before running the playbook:

```bash
export INTERSIGHT_API_KEY_ID="<your-api-key-id>"
export INTERSIGHT_API_PRIVATE_KEY="<absolute-path-to-your-Secretkey.txt>"
```

> If you use the Intersight EU instance, override `api_uri` in the playbook vars:
> `api_uri: "https://eu-central-1.intersight.com/api/v1"`

## Files

| File | Description |
|---|---|
| `list_server_vnics.yml` | Main playbook |
| `inventory` | Minimal inventory declaring localhost |
| `.gitignore` | Excludes key files (`APIKeyID.txt`, `Secretkey.txt`) and `*.har` files |

## Usage

```bash
ansible-playbook -i inventory list_server_vnics.yml
```

You will be prompted for the server name:

```
Enter the Intersight server name (exact match): IMM-FI1-2-3
```

The name must match exactly as it appears in Intersight (case-sensitive).

## Example output

```
TASK [Display resolved server]
ok: [localhost] => {
    "msg": "Resolved server 'IMM-FI1-2-3' → Moid: 6548e3cc76752d3401763669"
}

TASK [Display discovered vNIC count]
ok: [localhost] => {
    "msg": "Found 2 vNIC(s) on 'IMM-FI1-2-3'."
}

TASK [Print vNIC names and MAC addresses]
ok: [localhost] => (item=vnic0) => {
    "msg": "vNIC=vnic0 MAC=00:25:B5:12:34:56"
}
ok: [localhost] => (item=vnic1) => {
    "msg": "vNIC=vnic1 MAC=00:25:B5:65:43:21"
}

TASK [Completion message]
ok: [localhost] => {
    "msg": "Finished listing vNIC names and MAC addresses for 'IMM-FI1-2-3'."
}
```

## Running in Ansible Tower / AWX

`vars_prompt` is not supported in Tower/AWX — the interactive prompt is skipped in non-interactive pipelines. Instead, pass `server_name` as a **Survey** or **Extra Variable**:

1. In your Job Template, enable **Prompt on launch** for Extra Variables, or create a Survey with a text field named `server_name`
2. Store your Intersight credentials as Tower **Credentials** or set them as **Extra Variables** (use a credential type or Ansible Vault to keep the private key secure — never store it in plaintext)
3. Set the `INTERSIGHT_API_KEY_ID` and `INTERSIGHT_API_PRIVATE_KEY` environment variables via a custom credential type, or override `api_key_id` and `api_private_key` directly as Extra Variables

The rest of the playbook runs unchanged — no code modifications are required.

## Edge cases

- **Server not found** — the playbook fails with a descriptive message
- **Multiple servers match the name** — a warning is printed and the first result is used
- **No vNICs on the server** — the playbook prints an informational message and exits cleanly (no error)
