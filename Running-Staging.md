# Process

## Creating a droplet
1. Open the Brown Political Review project on DigitalOcean
2. Click "Create" > "Droplets" (top right)
3. Under "Choose an image", select "Snapshots", and choose the most recent staging snapshot
4. Under "Choose a plan", select the least expensive plan that can support the selected image
5. Under "Choose a datacenter region", select New York
6. For authentication, it is recommended to use the password option, since SSH key authentication sometimes causes issues.
7. Click "Create Droplet"

## Assigning a floating IP
1. Under "Resources" > "Unattached Floating IPs", there should be a floating IP listed – click "Assign to a Droplet"
2. On the right of the listed floating IP, click "More" > "Reassign" 
(DON'T search for a droplet and assign floating IP! This will create a new floating IP instead of assigning the existing one.)
3. Search for the staging droplet and select it

## Destroying the droplet
1. Go to Networking > unassign floating IP
2. Select the staging droplet and go to the Destroy page
3. Click "Destroy this droplet"