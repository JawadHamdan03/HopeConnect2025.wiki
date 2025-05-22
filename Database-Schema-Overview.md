[Database Schema](https://drive.google.com/file/d/16nNc67WewpPBrtquT5UmUJyE7f7B_1Ys/view?usp=sharing)


Relationships and Constraints
users can have multiple roles and can be linked to donations, sponsorships, volunteer tasks, and impact reports.

orphanages are linked to orphans, donations, and reviews.

orphans are associated with orphanages and can have multiple sponsorships.

sponsorships create a many-to-many relationship between users (sponsors) and orphans.

donations can be directed towards orphanages or emergency campaigns.

volunteer_tasks are assigned to users with the volunteer role.

impact_reports are submitted by donors to provide feedback on their contributions.

orphanage_reviews allow donors to rate and comment on orphanages they have interacted with.

emergency_campaigns and emergency_donations manage time-sensitive fundraising efforts.

partners represent external organizations collaborating with the platform.

revenue_transactions help in tracking the financial sustainability of the platform.

![image](https://github.com/user-attachments/assets/a8770c2b-2867-4023-a2f8-3d391a527256)
