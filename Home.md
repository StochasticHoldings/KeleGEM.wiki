Welcome to the KeleGEM wiki!


$ irb
>> require './lib/kele'
=> true
>> kele_client = Kele.new("Hannah.McExample@gmail.com", "abc123")
>> kele_client.create_submission(checkpoint_id, assignment_branch, assignment_commit_link, comment)
