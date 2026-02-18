# Learning-Roadmap
I've created a realistic, actionable 5-month plan that takes you from zero to job-ready.

import { useState, useEffect, useRef } from "react";

const FOLDERS = ["All Notes", "Personal", "Work", "Ideas", "Important"];
const FOLDER_COLORS = {
  "All Notes": "#c9a96e",
  "Personal": "#e07b6a",
  "Work": "#6a9ee0",
  "Ideas": "#8bc48a",
  "Important": "#c47dc4",
};

const style = `
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Lato:wght@300;400;700&display=swap');

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body { font-family: 'Lato', sans-serif; }

  .app {
    min-height: 100vh;
    background: #f5f0e8;
    background-image:
      radial-gradient(ellipse at 10% 10%, rgba(201,169,110,0.15) 0%, transparent 60%),
      radial-gradient(ellipse at 90% 80%, rgba(224,123,106,0.1) 0%, transparent 50%);
    display: flex;
    font-family: 'Lato', sans-serif;
    color: #3a2e22;
  }

  /* SIDEBAR */
  .sidebar {
    width: 220px;
    min-height: 100vh;
    background: #2c2218;
    padding: 32px 0;
    display: flex;
    flex-direction: column;
    gap: 8px;
    position: fixed;
    top: 0; left: 0; bottom: 0;
    z-index: 10;
  }

  .sidebar-logo {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    color: #c9a96e;
    padding: 0 24px 20px;
    border-bottom: 1px solid rgba(201,169,110,0.2);
    margin-bottom: 8px;
    letter-spacing: 0.5px;
  }

  .sidebar-logo span { color: #f5f0e8; }

  .folder-btn {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 10px 24px;
    background: none;
    border: none;
    color: #a89880;
    font-family: 'Lato', sans-serif;
    font-size: 14px;
    cursor: pointer;
    transition: all 0.2s;
    text-align: left;
    border-left: 3px solid transparent;
  }

  .folder-btn:hover { color: #f5f0e8; background: rgba(255,255,255,0.05); }

  .folder-btn.active {
    color: #f5f0e8;
    background: rgba(201,169,110,0.12);
    border-left-color: #c9a96e;
  }

  .folder-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  .folder-count {
    margin-left: auto;
    font-size: 11px;
    background: rgba(255,255,255,0.1);
    border-radius: 10px;
    padding: 1px 7px;
    color: #a89880;
  }

  /* MAIN */
  .main {
    margin-left: 220px;
    flex: 1;
    padding: 32px;
    max-width: calc(100vw - 220px);
  }

  .topbar {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 28px;
  }

  .search-wrap {
    flex: 1;
    position: relative;
  }

  .search-icon {
    position: absolute;
    left: 14px;
    top: 50%;
    transform: translateY(-50%);
    color: #a89880;
    font-size: 15px;
  }

  .search-input {
    width: 100%;
    padding: 11px 16px 11px 40px;
    background: #ede8df;
    border: 1.5px solid rgba(201,169,110,0.3);
    border-radius: 12px;
    font-family: 'Lato', sans-serif;
    font-size: 14px;
    color: #3a2e22;
    outline: none;
    transition: border-color 0.2s;
  }

  .search-input:focus { border-color: #c9a96e; background: #fff; }
  .search-input::placeholder { color: #b0a090; }

  .new-btn {
    padding: 11px 22px;
    background: #c9a96e;
    color: #2c2218;
    font-family: 'Lato', sans-serif;
    font-weight: 700;
    font-size: 14px;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.2s;
    white-space: nowrap;
    box-shadow: 0 2px 8px rgba(201,169,110,0.3);
  }

  .new-btn:hover { background: #b8945a; transform: translateY(-1px); box-shadow: 0 4px 12px rgba(201,169,110,0.4); }

  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: 26px;
    color: #2c2218;
    margin-bottom: 20px;
    font-weight: 600;
  }

  /* NOTES GRID */
  .notes-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 18px;
  }

  .note-card {
    background: #fff;
    border-radius: 16px;
    padding: 20px;
    box-shadow: 0 2px 12px rgba(58,46,34,0.08);
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
    border: 1.5px solid transparent;
    min-height: 140px;
    display: flex;
    flex-direction: column;
  }

  .note-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 24px rgba(58,46,34,0.13);
    border-color: rgba(201,169,110,0.3);
  }

  .note-card.pinned {
    background: linear-gradient(135deg, #fffdf7 0%, #fff9ed 100%);
    border-color: rgba(201,169,110,0.5);
  }

  .note-card-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 10px;
  }

  .note-folder-badge {
    font-size: 11px;
    font-weight: 700;
    padding: 3px 9px;
    border-radius: 20px;
    letter-spacing: 0.5px;
    text-transform: uppercase;
    opacity: 0.9;
  }

  .note-pin-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 16px;
    opacity: 0.4;
    transition: opacity 0.2s, transform 0.2s;
    padding: 0;
    line-height: 1;
  }

  .note-pin-btn:hover { opacity: 1; transform: scale(1.2); }
  .note-pin-btn.active { opacity: 1; }

  .note-title {
    font-family: 'Playfair Display', serif;
    font-size: 17px;
    font-weight: 600;
    color: #2c2218;
    margin-bottom: 6px;
    line-height: 1.3;
  }

  .note-preview {
    font-size: 13px;
    color: #7a6a5a;
    line-height: 1.5;
    flex: 1;
    overflow: hidden;
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
  }

  .note-date {
    font-size: 11px;
    color: #b0a090;
    margin-top: 12px;
  }

  .note-delete-btn {
    position: absolute;
    top: 12px;
    right: 40px;
    background: #fee;
    border: none;
    border-radius: 8px;
    padding: 3px 8px;
    font-size: 12px;
    color: #c06060;
    cursor: pointer;
    opacity: 0;
    transition: opacity 0.2s;
  }

  .note-card:hover .note-delete-btn { opacity: 1; }

  .empty-state {
    text-align: center;
    padding: 80px 0;
    color: #b0a090;
    grid-column: 1/-1;
  }

  .empty-icon { font-size: 48px; margin-bottom: 16px; }
  .empty-text { font-family: 'Playfair Display', serif; font-size: 20px; color: #a09080; }
  .empty-sub { font-size: 14px; margin-top: 6px; }

  /* MODAL */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(44,34,24,0.5);
    backdrop-filter: blur(4px);
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    animation: fadeIn 0.2s ease;
  }

  @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

  .modal {
    background: #fff;
    border-radius: 20px;
    width: 100%;
    max-width: 600px;
    padding: 32px;
    box-shadow: 0 20px 60px rgba(44,34,24,0.25);
    animation: slideUp 0.25s ease;
  }

  @keyframes slideUp { from { transform: translateY(20px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }

  .modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 24px;
  }

  .modal-title {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    color: #2c2218;
  }

  .modal-close {
    background: #f5f0e8;
    border: none;
    border-radius: 10px;
    width: 34px;
    height: 34px;
    font-size: 18px;
    cursor: pointer;
    color: #7a6a5a;
    transition: background 0.2s;
    display: flex; align-items: center; justify-content: center;
  }

  .modal-close:hover { background: #ede8df; color: #3a2e22; }

  .modal-field { margin-bottom: 18px; }

  .modal-label {
    display: block;
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: #a89880;
    margin-bottom: 7px;
  }

  .modal-input {
    width: 100%;
    padding: 12px 14px;
    background: #f5f0e8;
    border: 1.5px solid transparent;
    border-radius: 12px;
    font-family: 'Lato', sans-serif;
    font-size: 15px;
    color: #2c2218;
    outline: none;
    transition: border-color 0.2s, background 0.2s;
  }

  .modal-input:focus { border-color: #c9a96e; background: #fff; }

  .modal-textarea {
    min-height: 180px;
    resize: vertical;
    font-size: 14px;
    line-height: 1.7;
  }

  .modal-select {
    width: 100%;
    padding: 12px 14px;
    background: #f5f0e8;
    border: 1.5px solid transparent;
    border-radius: 12px;
    font-family: 'Lato', sans-serif;
    font-size: 14px;
    color: #2c2218;
    outline: none;
    cursor: pointer;
    appearance: none;
    transition: border-color 0.2s;
  }

  .modal-select:focus { border-color: #c9a96e; background: #fff; }

  .modal-footer {
    display: flex;
    gap: 12px;
    justify-content: flex-end;
    margin-top: 24px;
  }

  .btn-secondary {
    padding: 11px 22px;
    background: #f5f0e8;
    border: none;
    border-radius: 12px;
    font-family: 'Lato', sans-serif;
    font-weight: 700;
    font-size: 14px;
    color: #7a6a5a;
    cursor: pointer;
    transition: background 0.2s;
  }

  .btn-secondary:hover { background: #ede8df; }

  .btn-primary {
    padding: 11px 28px;
    background: #c9a96e;
    border: none;
    border-radius: 12px;
    font-family: 'Lato', sans-serif;
    font-weight: 700;
    font-size: 14px;
    color: #2c2218;
    cursor: pointer;
    transition: all 0.2s;
    box-shadow: 0 2px 8px rgba(201,169,110,0.3);
  }

  .btn-primary:hover { background: #b8945a; transform: translateY(-1px); }

  .pinned-section { margin-bottom: 28px; }
  .pinned-label {
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 1.5px;
    color: #c9a96e;
    margin-bottom: 14px;
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .loading { text-align: center; padding: 60px; color: #a89880; font-size: 16px; }
`;

function formatDate(ts) {
  const d = new Date(ts);
  return d.toLocaleDateString("en-US", { month: "short", day: "numeric", year: "numeric" });
}

export default function NotesApp() {
  const [notes, setNotes] = useState([]);
  const [activeFolder, setActiveFolder] = useState("All Notes");
  const [search, setSearch] = useState("");
  const [showModal, setShowModal] = useState(false);
  const [editNote, setEditNote] = useState(null);
  const [form, setForm] = useState({ title: "", content: "", folder: "Personal" });
  const [loaded, setLoaded] = useState(false);

  // Load from storage
  useEffect(() => {
    (async () => {
      try {
        const result = await window.storage.get("notes-data");
        if (result && result.value) setNotes(JSON.parse(result.value));
      } catch (e) { /* no data yet */ }
      setLoaded(true);
    })();
  }, []);

  // Save to storage
  const saveNotes = async (updated) => {
    setNotes(updated);
    try { await window.storage.set("notes-data", JSON.stringify(updated)); } catch (e) {}
  };

  const openNew = () => {
    setEditNote(null);
    setForm({ title: "", content: "", folder: activeFolder === "All Notes" ? "Personal" : activeFolder });
    setShowModal(true);
  };

  const openEdit = (note) => {
    setEditNote(note);
    setForm({ title: note.title, content: note.content, folder: note.folder });
    setShowModal(true);
  };

  const handleSave = () => {
    if (!form.title.trim()) return;
    let updated;
    if (editNote) {
      updated = notes.map(n => n.id === editNote.id ? { ...n, ...form, updatedAt: Date.now() } : n);
    } else {
      const newNote = { id: Date.now().toString(), ...form, pinned: false, createdAt: Date.now(), updatedAt: Date.now() };
      updated = [newNote, ...notes];
    }
    saveNotes(updated);
    setShowModal(false);
  };

  const deleteNote = (e, id) => {
    e.stopPropagation();
    saveNotes(notes.filter(n => n.id !== id));
  };

  const togglePin = (e, id) => {
    e.stopPropagation();
    saveNotes(notes.map(n => n.id === id ? { ...n, pinned: !n.pinned } : n));
  };

  const folderCounts = FOLDERS.reduce((acc, f) => {
    acc[f] = f === "All Notes" ? notes.length : notes.filter(n => n.folder === f).length;
    return acc;
  }, {});

  const filtered = notes
    .filter(n => activeFolder === "All Notes" || n.folder === activeFolder)
    .filter(n => !search || n.title.toLowerCase().includes(search.toLowerCase()) || n.content.toLowerCase().includes(search.toLowerCase()));

  const pinned = filtered.filter(n => n.pinned);
  const unpinned = filtered.filter(n => !n.pinned);

  return (
    <>
      <style>{style}</style>
      <div className="app">
        {/* SIDEBAR */}
        <aside className="sidebar">
          <div className="sidebar-logo">📓 <span>Nota</span></div>
          {FOLDERS.map(f => (
            <button key={f} className={`folder-btn ${activeFolder === f ? "active" : ""}`} onClick={() => setActiveFolder(f)}>
              <span className="folder-dot" style={{ background: FOLDER_COLORS[f] }} />
              {f}
              <span className="folder-count">{folderCounts[f]}</span>
            </button>
          ))}
        </aside>

        {/* MAIN */}
        <main className="main">
          <div className="topbar">
            <div className="search-wrap">
              <span className="search-icon">🔍</span>
              <input className="search-input" placeholder="Search notes..." value={search} onChange={e => setSearch(e.target.value)} />
            </div>
            <button className="new-btn" onClick={openNew}>+ New Note</button>
          </div>

          <h1 className="section-title">{activeFolder}</h1>

          {!loaded ? <div className="loading">Loading your notes...</div> : (
            <>
              {pinned.length > 0 && (
                <div className="pinned-section">
                  <div className="pinned-label">📌 Pinned</div>
                  <div className="notes-grid">
                    {pinned.map(note => <NoteCard key={note.id} note={note} onOpen={openEdit} onDelete={deleteNote} onPin={togglePin} />)}
                  </div>
                </div>
              )}
              <div className="notes-grid">
                {unpinned.length === 0 && pinned.length === 0 ? (
                  <div className="empty-state">
                    <div className="empty-icon">📝</div>
                    <div className="empty-text">No notes yet</div>
                    <div className="empty-sub">Click "+ New Note" to get started</div>
                  </div>
                ) : unpinned.map(note => <NoteCard key={note.id} note={note} onOpen={openEdit} onDelete={deleteNote} onPin={togglePin} />)}
              </div>
            </>
          )}
        </main>

        {/* MODAL */}
        {showModal && (
          <div className="modal-overlay" onClick={() => setShowModal(false)}>
            <div className="modal" onClick={e => e.stopPropagation()}>
              <div className="modal-header">
                <h2 className="modal-title">{editNote ? "Edit Note" : "New Note"}</h2>
                <button className="modal-close" onClick={() => setShowModal(false)}>×</button>
              </div>
              <div className="modal-field">
                <label className="modal-label">Title</label>
                <input className="modal-input" placeholder="Note title..." value={form.title} onChange={e => setForm(f => ({ ...f, title: e.target.value }))} autoFocus />
              </div>
              <div className="modal-field">
                <label className="modal-label">Content</label>
                <textarea className="modal-input modal-textarea" placeholder="Write your note here..." value={form.content} onChange={e => setForm(f => ({ ...f, content: e.target.value }))} />
              </div>
              <div className="modal-field">
                <label className="modal-label">Folder</label>
                <select className="modal-select" value={form.folder} onChange={e => setForm(f => ({ ...f, folder: e.target.value }))}>
                  {FOLDERS.filter(f => f !== "All Notes").map(f => <option key={f}>{f}</option>)}
                </select>
              </div>
              <div className="modal-footer">
                <button className="btn-secondary" onClick={() => setShowModal(false)}>Cancel</button>
                <button className="btn-primary" onClick={handleSave}>Save Note</button>
              </div>
            </div>
          </div>
        )}
      </div>
    </>
  );
}

function NoteCard({ note, onOpen, onDelete, onPin }) {
  const color = FOLDER_COLORS[note.folder] || "#c9a96e";
  return (
    <div className={`note-card ${note.pinned ? "pinned" : ""}`} onClick={() => onOpen(note)}>
      <div className="note-card-top">
        <span className="note-folder-badge" style={{ background: color + "22", color }}>{note.folder}</span>
        <button className={`note-pin-btn ${note.pinned ? "active" : ""}`} onClick={e => onPin(e, note.id)} title={note.pinned ? "Unpin" : "Pin"}>
          📌
        </button>
      </div>
      <button className="note-delete-btn" onClick={e => onDelete(e, note.id)}>Delete</button>
      <div className="note-title">{note.title}</div>
      {note.content && <div className="note-preview">{note.content}</div>}
      <div className="note-date">{formatDate(note.updatedAt)}</div>
    </div>
  );
}
