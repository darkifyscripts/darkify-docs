# Troubleshooting

### The creator does not open

On ESX you need the `admin` or `superadmin` group. On QBCore, Qbox and ox\_core you need the matching ACE permission. The `restaurantcreator` ACE permission works on all of them.

### The console says the framework is invalid or undetected

Start your framework before this resource, or set `Config.Framework` to `'esx'`, `'qbcore'`, `'qbox'` or `'ox'`.

### A recipe or drink does not work

Check that the items exist in your inventory (`ox_inventory` or `qb-inventory`).

### Staff see no options

The restaurant's job name must match the job in your framework (the group name on ox\_core).

### The company gets no money

With `payTo = 'society'`:

* **ESX:** the `society_<job>` account must exist in `esx_addonaccount`.
* **QBCore and Qbox:** `Renewed-Banking`, `qb-banking` or `qb-management` must be running.
* **ox\_core:** the group needs a group account.

### Pending invoices disappeared

They are kept in memory and do not survive a restart.
