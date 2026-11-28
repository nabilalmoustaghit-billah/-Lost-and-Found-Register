    def confirm_match(self, lost_id, found_id):
        if lost_id not in self.reports or found_id not in self.reports:
            return False

        lost = self.reports[lost_id]
        found = self.reports[found_id]

        if lost.report_type.lower() != "lost" or found.report_type.lower() != "found":
            return False

        if lost.status != "Open" or found.status != "Open":
            return False

        lost.status = "Resolved"
        found.status = "Resolved"
        lost.linked_id = found_id
        found.linked_id = lost_id
        return True
