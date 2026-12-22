# Troubleshooting

## `/restaurantcreator` does not open

Your ESX group must be `admin` or `superadmin`, or you need the `restaurantcreator` ACE permission.

## A recipe or drink does not work

Check that every item exists in `ox_inventory`.

## Employees see no options

The restaurant's job name must match the ESX job.

## Invoice money does not reach the company

With `payTo = 'society'`, the `society_<job>` account must exist in `esx_addonaccount`.

## Pending invoices disappeared

They are kept in memory only and do not survive a restart.

## Support

[Discord](https://discord.gg/Ny85BNqnYN) · [Tebex](https://darkify-scripts.tebex.store/) · [Video](https://youtu.be/u4vDhV82hLk)
