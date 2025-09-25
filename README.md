# Attendence-
/*
TeacherDashboard.jsx
Single-file React + Tailwind teacher dashboard starter
How to use:
1. Create a React app (Vite or CRA). Example with Vite:
   npm create vite@latest my-app -- --template react
   cd my-app
   npm install
2. Install TailwindCSS (follow Tailwind docs). Quick steps (Tailwind + PostCSS):
   npm install -D tailwindcss postcss autoprefixer
   npx tailwindcss init -p
   // configure tailwind.config.js content paths to ./src/**/*.{js,jsx}
   // add @tailwind base; @tailwind components; @tailwind utilities; to ./src/index.css
3. Copy this file into ./src/components/TeacherDashboard.jsx and import it in App.jsx
   import TeacherDashboard from './components/TeacherDashboard'
   function App(){ return <TeacherDashboard/> }
4. Run dev server: npm run dev

This component is intentionally self-contained and uses local state and mock data so you can run it immediately. Replace mock data and functions with API calls to connect to your backend.

Features included:
- Header, sidebar, stats, action buttons
- Student list with mark Present/Absent/Late toggles
- Bulk actions: mark all present/absent
- CSV import (simple parser) and CSV export
- Local filtering and search
- Accessible components and keyboard-friendly buttons
- Clear places to plug in APIs (fetchAttendance, submitAttendance)

Notes: This is a starter. For production use, add validation, authentication, better CSV parsing, optimistic UI, real-time updates (websockets), and tests.
*/

import React, { useState, useMemo, useEffect } from 'react'

// Mock student data generator
const initialStudents = Array.from({ length: 25 }, (_, i) => ({
  id: i + 1,
  name: ['Rahul Kumar','Priya Singh','Aman Verma','Neha Patel','Sahil Joshi','Anita Rao','Dev Sharma','Ritu Agarwal','Vikram Das','Karan Mehta'][i % 10] + ' ' + (i+1),
  roll: i + 1,
  status: 'unknown', // 'present' | 'absent' | 'late' | 'unknown'
}))

export default function TeacherDashboard(){
  const [students, setStudents] = useState(initialStudents)
  const [query, setQuery] = useState('')
  const [date, setDate] = useState(new Date().toISOString().slice(0,10))
  const [filter, setFilter] = useState('all')
  const [selectedIds, setSelectedIds] = useState(new Set())

  useEffect(()=>{
    // Placeholder: fetch attendance for `date` from server
    // fetchAttendance(date).then(setStudents)
  }, [date])

  const stats = useMemo(()=>{
    const total = students.length
    const present = students.filter(s => s.status==='present').length
    const absent = students.filter(s => s.status==='absent').length
    const late = students.filter(s => s.status==='late').length
    const percent = total ? Math.round((present/total)*100) : 0
    return { total, present, absent, late, percent }
  }, [students])

  function toggleStatus(id, newStatus){
    setStudents(prev => prev.map(s => s.id===id ? {...s, status: newStatus} : s))
    // Optionally: queue API update here
    // submitSingle(id, newStatus)
  }

  function bulkMark(status){
    setStudents(prev => prev.map(s => selectedIds.has(s.id) ? {...s, status} : s))
    setSelectedIds(new Set())
    // Optionally: submit bulk to API
  }

  function toggleSelect(id){
    setSelectedIds(prev => {
      const copy = new Set(prev)
      if(copy.has(id)) copy.delete(id)
      else copy.add(id)
      return copy
    })
  }

  function selectAllVisible(visible){
    if(visible.length===0) return
    const ids = new Set(visible.map(s=>s.id))
    setSelectedIds(prev => {
      const copy = new Set(prev)
      let allPresent = visible.every(s => copy.has(s.id))
      if(allPresent){ // unselect
        visible.forEach(s=>copy.delete(s.id))
      } else { // select
        visible.forEach(s=>copy.add(s.id))
      }
      return copy
    })
  }

  function handleImportCSV(text){
    // Very simple CSV parser: expects name,roll,status per line (header optional)
    const lines = text.split(/\r?\n/).map(l=>l.trim()).filter(Boolean)
    const parsed = []
    for(const line of lines){
      const cols = line.split(',').map(c=>c.trim())
      if(cols.length<2) continue
      const name = cols[0]
      const roll = parseInt(cols[1]) || (students.length + parsed.length + 1)
      const status = (cols[2] || 'unknown').toLowerCase()
      parsed.push({ id: Date.now() + Math.random(), name, roll, status })
    }
    setStudents(prev => [...prev, ...parsed])
  }

  function downloadCSV(){
    const header = 'roll,name,status\n'
    const body = students.map(s=>`${s.roll},${s.name},${s.status}`).join('\n')
    const blob = new Blob([header+body], { type: 'text/csv' })
    const url = URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = url
    a.download = `attendance-${date}.csv`
    a.click()
    URL.revokeObjectURL(url)
  }

  const visible = useMemo(()=>{
    return students.filter(s => {
      if(filter==='present' && s.status!=='present') return false
      if(filter==='absent' && s.status!=='absent') return false
      if(filter==='late' && s.status!=='late') return false
      if(query){
        const q = query.toLowerCase()
        return s.name.toLowerCase().includes(q) || String(s.roll).includes(q)
      }
      return true
    })
  }, [students, filter, query])

  return (
    <div className="min-h-screen bg-gray-50 text-gray-800">
      <div className="max-w-7xl mx-auto p-4">
        {/* Header */}
        <header className="flex items-center justify-between py-3">
          <div className="flex items-center gap-4">
            <div className="w-12 h-12 bg-blue-600 text-white flex items-center justify-center rounded-lg font-bold">S</div>
            <div>
              <div className="text-lg font-semibold">Teacher Dashboard</div>
              <div className="text-sm text-gray-500">Class 10A • Section - A</div>
            </div>
          </div>
          <div className="flex items-center gap-3">
            <input type="date" value={date} onChange={e=>setDate(e.target.value)} className="border rounded px-2 py-1" />
            <input placeholder="Search student or roll..." value={query} onChange={e=>setQuery(e.target.value)} className="border rounded px-2 py-1" />
            <button onClick={downloadCSV} className="bg-green-600 text-white px-3 py-1 rounded">Export CSV</button>
          </div>
        </header>

        <div className="grid grid-cols-12 gap-6 mt-4">
          {/* Sidebar */}
          <aside className="col-span-3 bg-white rounded-lg p-4 shadow-sm">
            <nav className="flex flex-col gap-2">
              <button className="text-left p-2 rounded hover:bg-gray-100">Today's Attendance</button>
              <button className="text-left p-2 rounded hover:bg-gray-100">Classes</button>
              <button className="text-left p-2 rounded hover:bg-gray-100">Reports</button>
              <button className="text-left p-2 rounded hover:bg-gray-100">Settings</button>
            </nav>

            <div className="mt-6">
              <div className="text-sm text-gray-500">Quick Filters</div>
              <div className="flex gap-2 mt-2">
                <button onClick={()=>setFilter('all')} className={`px-2 py-1 rounded ${filter==='all'?'bg-blue-600 text-white':''}`}>All</button>
                <button onClick={()=>setFilter('present')} className={`px-2 py-1 rounded ${filter==='present'?'bg-blue-600 text-white':''}`}>Present</button>
                <button onClick={()=>setFilter('absent')} className={`px-2 py-1 rounded ${filter==='absent'?'bg-blue-600 text-white':''}`}>Absent</button>
                <button onClick={()=>setFilter('late')} className={`px-2 py-1 rounded ${filter==='late'?'bg-blue-600 text-white':''}`}>Late</button>
              </div>
            </div>

            <div className="mt-6 text-sm text-gray-600">
              <div>Total: <strong>{stats.total}</strong></div>
              <div>Present: <strong>{stats.present}</strong></div>
              <div>Absent: <strong>{stats.absent}</strong></div>
              <div>Late: <strong>{stats.late}</strong></div>
              <div className="mt-2">Attendance: <strong>{stats.percent}%</strong></div>
            </div>
          </aside>

          {/* Main */}
          <main className="col-span-9">
            <div className="bg-white rounded-lg p-4 shadow-sm">
              <div className="flex items-center justify-between">
                <div className="font-semibold">Students — {visible.length} shown</div>
                <div className="flex items-center gap-2">
                  <button onClick={()=>selectAllVisible(visible)} className="px-3 py-1 border rounded">Toggle Select Visible</button>
                  <button onClick={()=>bulkMark('present')} className="px-3 py-1 bg-blue-600 text-white rounded">Mark Present</button>
                  <button onClick={()=>bulkMark('absent')} className="px-3 py-1 bg-red-600 text-white rounded">Mark Absent</button>
                </div>
              </div>

              <div className="mt-4 overflow-x-auto">
                <table className="w-full table-auto">
                  <thead className="text-left text-sm text-gray-600">
                    <tr>
                      <th className="px-2 py-2">#</th>
                      <th className="px-2 py-2">Roll</th>
                      <th className="px-2 py-2">Name</th>
                      <th className="px-2 py-2">Status</th>
                      <th className="px-2 py-2">Actions</th>
                    </tr>
                  </thead>
                  <tbody>
                    {visible.map((s, idx)=> (
                      <tr key={s.id} className={`border-t ${idx%2?'bg-gray-50':''}`}>
                        <td className="px-2 py-3">
                          <input type="checkbox" checked={selectedIds.has(s.id)} onChange={()=>toggleSelect(s.id)} />
                        </td>
                        <td className="px-2 py-3">{s.roll}</td>
                        <td className="px-2 py-3">{s.name}</td>
                        <td className="px-2 py-3">{s.status}</td>
                        <td className="px-2 py-3">
                          <div className="flex gap-2">
                            <button onClick={()=>toggleStatus(s.id,'present')} className="px-2 py-1 rounded border">P</button>
                            <button onClick={()=>toggleStatus(s.id,'absent')} className="px-2 py-1 rounded border">A</button>
                            <button onClick={()=>toggleStatus(s.id,'late')} className="px-2 py-1 rounded border">L</button>
                          </div>
                        </td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>

              <div className="mt-4 flex items-center justify-between">
                <div className="text-sm text-gray-600">Selected: {selectedIds.size}</div>
                <div className="flex items-center gap-2">
                  <ImportCSV onImport={handleImportCSV} />
                  <button onClick={()=>{ /* placeholder save */ alert('Saved locally (replace with API)') }} className="px-3 py-1 bg-indigo-600 text-white rounded">Save Attendance</button>
                </div>
              </div>

            </div>

            {/* small visual chart */}
            <div className="mt-4 bg-white rounded-lg p-4 shadow-sm">
              <div className="font-semibold">Attendance Overview</div>
              <div className="mt-3 h-40 flex items-end gap-4">
                <Bar label="Present" value={stats.present} max={stats.total} />
                <Bar label="Absent" value={stats.absent} max={stats.total} />
                <Bar label="Late" value={stats.late} max={stats.total} />
              </div>
            </div>

          </main>
        </div>
      </div>
    </div>
  )
}

function Bar({ label, value, max }){
  const height = max ? Math.round((value/max)*100) : 0
  return (
    <div className="flex-1 flex flex-col items-center">
      <div className="text-sm">{label}</div>
      <div className="w-full h-28 bg-gray-100 rounded flex items-end">
        <div style={{ height: `${height}%` }} className="w-full rounded bg-gradient-to-t from-blue-500 to-blue-300" />
      </div>
      <div className="text-sm mt-1">{value}</div>
    </div>
  )
}

function ImportCSV({ onImport }){
  const [open, setOpen] = useState(false)
  const [text, setText] = useState('')
  return (
    <div>
      <button onClick={()=>setOpen(o=>!o)} className="px-3 py-1 border rounded">Import CSV</button>
      {open && (
        <div className="mt-2 p-3 border rounded bg-gray-50">
          <div className="text-xs text-gray-600 mb-2">Paste CSV rows (name,roll,status) each line. Example: Rahul,1,present</div>
          <textarea value={text} onChange={e=>setText(e.target.value)} rows={4} className="w-full border p-2 rounded" />
          <div className="mt-2 flex gap-2">
            <button onClick={()=>{ onImport(text); setText(''); setOpen(false)}} className="px-3 py-1 bg-green-600 text-white rounded">Import</button>
            <button onClick={()=>{ setText(''); setOpen(false)}} className="px-3 py-1 border rounded">Cancel</button>
          </div>
        </div>
      )}
    </div>
  )
}

