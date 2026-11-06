(handson-service)=
# Concurrent web server simulation

In this exercise we want to simulate the processing of requests
arriving on a web service.

- The input requests are provided in a text file, one request per
  line.
- Requests must be sorted according to a priority criterion (integer
  value):
  - Downloading of files receive lowest priority.
  - Request concerning users (creation, revoking, access rights)
    receive highest priority.
- Requests must be processed as fast as possible.

## Objective

Write an application that:

- Stores the requests in a queue.
- Spawn new threads as needed to process requests.
- Limit the total number of threads to $N$.

Each thread must:

- Simulate the processing of the request by waiting more or less time
  depending on the task to accomplish (downloading takes more time
  than changing access rights for instance).
- Process the next request if any is available, and do terminate only
  when the queue of requests is empty.

## Input

Here is an excerpt of the requests arriving on the service that we
will use for this exercise. The file contains one request per line:

```text
Upload file configs/projects/video_762.xlsx
List files in folder uploads
Revoke user julian
Create user nathan
Get size of file videos/file_286.json
Convert file configs/file_233.tar.gz into tmp/file_162.tar.gz
Rename file media/uploads/report_466.avi docs/audio_587.json
Give write access rights of folder downloads to user zach
```

The full requests file is available here
[fake_service_requests.txt](media/fake_service_requests.txt).

## Command line arguments

The program must accept the following command line arguments:

- `-i/--input <file>`: the input file containing the requests.
- `-n <integer>`: the maximum number of threads that can be active at
  the same time.
