# AI-Estimator-iPad
import SwiftUI

// MARK: - Models

enum JobStatus: String {
    case draft = "Draft"
    case sent = "Sent"
    case approved = "Approved"
}

struct Job: Identifiable {
    let id = UUID()
    let name: String
    let client: String
    let status: JobStatus
}

// MARK: - Sample Data

let sampleJobs: [Job] = [
    Job(name: "Living Room Cove Lighting", client: "Smith Residence", status: .draft),
    Job(name: "Retail Display LEDs", client: "Bright Co.", status: .sent),
    Job(name: "Film Set Accent Lighting", client: "Studio A", status: .approved),
    Job(name: "Custom LED Wall Art", client: "Private Collector", status: .draft)
]

// MARK: - Dashboard View

struct DashboardView: View {
    @State private var jobs: [Job] = sampleJobs
    
    private let columns = [
        GridItem(.flexible(), spacing: 16),
        GridItem(.flexible(), spacing: 16)
    ]
    
    var body: some View {
        NavigationStack {
            ScrollView {
                LazyVGrid(columns: columns, spacing: 16) {
                    ForEach(jobs) { job in
                        NavigationLink {
                            JobDetailView(job: job)
                        } label: {
                            JobCardView(job: job)
                        }
                        .buttonStyle(.plain)
                    }
                }
                .padding()
            }
            .navigationTitle("Jobs")
            .toolbar {
                ToolbarItem(placement: .topBarTrailing) {
                    Button {
                        // Placeholder for New Job action
                    } label: {
                        Label("New Job", systemImage: "plus")
                    }
                }
            }
        }
    }
}

// MARK: - Job Card View

struct JobCardView: View {
    let job: Job
    
    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            Text(job.name)
                .font(.headline)
                .foregroundStyle(.primary)
            
            Text(job.client)
                .font(.subheadline)
                .foregroundStyle(.secondary)
            
            Spacer()
            
            Text(job.status.rawValue)
                .font(.caption)
                .padding(.horizontal, 8)
                .padding(.vertical, 4)
                .background(statusColor.opacity(0.2))
                .foregroundStyle(statusColor)
                .clipShape(Capsule())
        }
        .padding()
        .frame(maxWidth: .infinity, minHeight: 140)
        .background(
            RoundedRectangle(cornerRadius: 12)
                .fill(Color(.secondarySystemBackground))
        )
    }
    
    private var statusColor: Color {
        switch job.status {
        case .draft:
            return .orange
        case .sent:
            return .blue
        case .approved:
            return .green
        }
    }
}

// MARK: - Job Detail Placeholder

struct JobDetailView: View {
    let job: Job
    
    var body: some View {
        VStack(spacing: 16) {
            Text(job.name)
                .font(.largeTitle)
            
            Text("Client: \(job.client)")
                .font(.title3)
            
            Text("Status: \(job.status.rawValue)")
                .font(.headline)
            
            Spacer()
        }
        .padding()
        .navigationTitle("Job Detail")
    }
}

// MARK: - Preview

#Preview {
    DashboardView()
}
