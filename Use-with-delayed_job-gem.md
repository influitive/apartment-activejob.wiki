In order to use it with delayed_job gem, ensure to add ```Delayed::Backend::ActiveRecord::Job``` to excluded tenant models.

Otherwise jobs will be saved in tenanted database and will never be read by delayed_job gem.