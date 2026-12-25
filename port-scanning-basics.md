# Port Scanning Basics

Throughout the different levels I completed, there were a few instances in which I needed
to find what is running on a system, which ports are listening, and what protocol a given port uses

- `nmap -p (RangeStart)-(RangeEnd) (ip)`: Probes a given range and reports back which ports have something
  listening.
  
- `openssl s_client -connect (ip):(port)`: Shows whether the port uses TLS. Knowing what port is open isn't enough to
  interact with it.

- Sometimes there would be services that just echo input back. Sending a known value and seeing what returns help to
  separate noise from real services.



