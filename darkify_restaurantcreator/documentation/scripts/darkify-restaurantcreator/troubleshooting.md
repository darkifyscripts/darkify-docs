# Troubleshooting

### The creator does not open

You need `admin`, `superadmin` or the `restaurantcreator` ACE permission.

### A recipe or drink does not work

Check that the items exist in `ox_inventory`.

### Staff see no options

The restaurant's job name must match the ESX job.

### The company gets no money

With `payTo = 'society'`, the `society_<job>` account must exist in `esx_addonaccount`.

### Pending invoices disappeared

They are kept in memory and do not survive a restart.
