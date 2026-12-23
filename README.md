# k3s-tenant-test

Throwaway test fixture for the homelab DMZ k3s platform (W8 #755, phase P4c). Flux reconciles `deploy/` into one tenant
namespace; the platform tests push commits here and check that they are applied. No application, no data, no secrets.
Delete after P4c.
